<script>
  import { onMount } from 'svelte'
  import { get as idbGet, set as idbSet } from 'idb-keyval'
  import { openDatabase, createDatabase, closeDatabase, getDatabaseData, getDatabaseInfo, loadVaultFile } from '../wasm.js'
  import { selectedFile, dbItems, secondaryVaults, toast } from '../store.js'
  import {
    isBiometricSupported, isBiometricEnrolled, isBiometricEnrolledForFile,
    enrollBiometric, unlockWithBiometric, clearBiometricForFile,
  } from './biometric.js'
  import { getSecondaryCredentials } from './secondaryVaults.js'
  import { getRecentHandles, pushRecentHandle, pushRecentName } from './recentHandles.js'
  import Icon from './Icon.svelte'

  let { onopened, autoBiometric = true, isPopup = false } = $props()

  const appVersion = (__APP_VERSION__.match(/^v?\d+\.\d+\.\d+/) ?? [__APP_VERSION__])[0]

  function focusOnMount(node, condition = true) {
    if (condition) setTimeout(() => node.focus(), 0)
  }

  // 'landing' | 'unlock' | 'creating'
  let mode       = $state('landing')
  let fileHandle = $state(null)
  let password   = $state('')
  let showPw     = $state(false)
  let error      = $state('')
  let busy       = $state(false)

  let biometricAvailable = $state(false)
  let biometricEnrolled  = $state(false)
  let enrollOnUnlock     = $state(false)

  const supportsFilePicker = typeof window !== 'undefined' && typeof window.showOpenFilePicker === 'function'

  let fallbackFile   = $state(null)  // File object when supportsFilePicker is false
  let fileInputEl    = $state(null)
  let rememberedName = $state(null)  // filename remembered from IDB when no handle is available
  let awaitingFilePick = $state(false) // true when unlock() is waiting for file picker

  onMount(async () => {
    biometricAvailable = await isBiometricSupported()

    try {
      const handles = await getRecentHandles()
      if (!handles.length) return
      const entry = handles[0]

      if (!entry.handle) {
        // Fallback path (no File System Access API): show remembered filename and
        // let the user pick the file again when they click Unlock.
        if (entry.name) { rememberedName = entry.name; mode = 'unlock' }
        return
      }

      if (!supportsFilePicker) return
      fileHandle = entry.handle
      mode = 'unlock'
      biometricEnrolled = entry.uuid
        ? await isBiometricEnrolled(entry.uuid)
        : await isBiometricEnrolledForFile(fileHandle.name)
      // queryPermission is a Chrome extension; guard for Firefox.
      const status = fileHandle.queryPermission
        ? await fileHandle.queryPermission({ mode: 'read' })
        : 'prompt'
      if (status == 'granted' && biometricEnrolled && autoBiometric) unlockBiometric()
    } catch {}
  })

  async function pickFile() {
    try {
      ;[fileHandle] = await window.showOpenFilePicker({
        types: [{ description: 'Password Safe', accept: { 'application/octet-stream': ['.psafe3', '.dat'] } }],
        mode: 'readwrite',
      })
      mode = 'unlock'
      error = ''
      password = ''
      enrollOnUnlock = false
      biometricEnrolled = await isBiometricEnrolledForFile(fileHandle.name)
    } catch (e) {
      if (e.name !== 'AbortError') error = e.message
    }
  }

  function pickFileFallback() {
    fileInputEl.click()
  }

  async function onFileInputChange(e) {
    const file = e.target.files?.[0]
    if (!file) return
    e.target.value = ''
    fallbackFile = file
    mode = 'unlock'
    error = ''
    if (awaitingFilePick) {
      awaitingFilePick = false
      await unlock()
    } else {
      password = ''
      enrollOnUnlock = false
      biometricEnrolled = await isBiometricEnrolledForFile(file.name)
    }
  }

  async function unlock() {
    if (!password) return
    if (!fileHandle && !fallbackFile) {
      // No file loaded yet (remembered name only) — open picker first, then resume.
      awaitingFilePick = true
      fileInputEl.click()
      return
    }
    busy = true; error = ''
    try {
      let buf
      if (fallbackFile) {
        buf = await fallbackFile.arrayBuffer()
      } else {
        // requestPermission is a Chrome extension; guard for Firefox.
        // Request readwrite so createWritable() works on Android; fall back to read if denied.
        if (fileHandle.requestPermission) {
          let perm = await fileHandle.requestPermission({ mode: 'readwrite' })
          if (perm !== 'granted') {
            perm = await fileHandle.requestPermission({ mode: 'read' })
            if (perm !== 'granted') { error = 'File access was denied.'; return }
          }
        }
        let file
        try { file = await fileHandle.getFile() } catch (e) {
          if (e.name === 'NotFoundError') { await handleFileMissing(); return }
          throw e
        }
        buf = await file.arrayBuffer()
      }
      const vaultUuid = openDatabase(new Uint8Array(buf), password)
      if (enrollOnUnlock && biometricAvailable && !biometricEnrolled) {
        try {
          const fname = fallbackFile?.name ?? fileHandle?.name
          await enrollBiometric(password, vaultUuid, fname)
          biometricEnrolled = true
        } catch (e) {
          console.error(e)
          toast.set({
            message: e.name === 'NotAllowedError'
              ? 'Biometric/PIN setup cancelled.'
              : `Biometric/PIN setup failed: ${e.message}`,
          })
        }
      }
      dbItems.set(getDatabaseData(vaultUuid))
      if (fallbackFile) {
        selectedFile.set({ handle: null, name: fallbackFile.name, readonly: true, uuid: vaultUuid })
        try { await pushRecentName(fallbackFile.name, vaultUuid) } catch {}
      } else {
        const writable = await probeWriteAccess(fileHandle)
        selectedFile.set({ handle: fileHandle, name: fileHandle.name, readonly: !writable, uuid: vaultUuid })
        try { await pushRecentHandle(fileHandle, vaultUuid) } catch {}
        await autoUnlockSecondaries(vaultUuid)
      }
      enrollOnUnlock = false
      onopened()
    } catch (e) {
      error = 'Wrong password or invalid file.'
      console.error(e)
    } finally {
      password = ''
      busy = false
    }
  }

  async function unlockBiometric() {
    // 1. Guard against re-entry
    if (busy) return; busy = true
    error = ''
    let biometricPassword = null

    try {
      const fname = fileHandle?.name ?? fallbackFile?.name

      // 2. Request file permission (file handle path only — user activation requirement)
      // Request readwrite so createWritable() works on Android; fall back to read if denied.
      if (fileHandle) {
        if (fileHandle.requestPermission) {
          let perm = await fileHandle.requestPermission({ mode: 'readwrite' })
          if (perm !== 'granted') {
            perm = await fileHandle.requestPermission({ mode: 'read' })
            if (perm !== 'granted') { error = 'File access was denied.'; return }
          }
        }
      }

      // 3. Authenticate with Biometric
      try {
        biometricPassword = await unlockWithBiometric(fname)
      } catch (e) {
        error = e.name === 'NotAllowedError' ? 'Biometric authentication cancelled.' : e.message
        console.error(e)
        return
      }

      // 4. Read file bytes
      let buf
      if (fileHandle) {
        let file
        try {
          file = await fileHandle.getFile()
        } catch (e) {
          if (e.name === 'NotFoundError') { await handleFileMissing(); return }
          throw e
        }
        buf = await file.arrayBuffer()
      } else {
        buf = await fallbackFile.arrayBuffer()
      }

      // 5. Decrypt and Open
      let vaultUuid
      try {
        vaultUuid = openDatabase(new Uint8Array(buf), biometricPassword)
      } catch (e) {
        console.error("[DEBUG] Decryption failed. Error:", e)
        await clearBiometricForFile(fname)
        biometricEnrolled = false
        error = 'Biometric/PIN unlock is out of date — please enter your master password.'
        return
      }

      // 6. UI/State updates
      dbItems.set(getDatabaseData(vaultUuid))
      if (fileHandle) {
        const writable = await probeWriteAccess(fileHandle)
        selectedFile.set({ handle: fileHandle, name: fileHandle.name, readonly: !writable, uuid: vaultUuid })
        await pushRecentHandle(fileHandle, vaultUuid)
        await autoUnlockSecondaries(vaultUuid)
      } else {
        selectedFile.set({ handle: null, name: fname, readonly: true, uuid: vaultUuid })
      }
      onopened()

    } catch (e) {
      console.error(e)
      error = 'An unexpected error occurred.'
    } finally {
      biometricPassword = null
      busy = false
    }
  }

  async function create() {
    if (!password) return
    busy = true; error = ''
    try {
      const vaultUuid = createDatabase(password)
      dbItems.set(getDatabaseData(vaultUuid))
      selectedFile.set({ handle: null, name: 'New vault', uuid: vaultUuid })
      password = ''
      onopened()
    } catch (e) {
      error = e.message
    } finally {
      password = ''
      busy = false
    }
  }

  async function autoUnlockSecondaries(primaryUuid) {
    try {
      const credentials = await getSecondaryCredentials(primaryUuid)
      if (credentials.length === 0) return
      const opened = []
      for (const cred of credentials) {
        const handle = cred.handle
        let secondaryPassword = cred.masterPassword
        cred.masterPassword = ''
        if (!handle) {
          secondaryPassword = ''
          continue // no stored handle; user must manually re-link
        }
        try {
          if (handle.requestPermission) {
            let perm = await handle.requestPermission({ mode: 'readwrite' })
            if (perm !== 'granted') {
              perm = await handle.requestPermission({ mode: 'read' })
              if (perm !== 'granted') continue
            }
          }
          const vaultUuid = await loadVaultFile(handle, secondaryPassword)
          if (vaultUuid !== cred.vaultUuid) { closeDatabase(vaultUuid); continue }
          const info  = getDatabaseInfo(vaultUuid)
          const items = getDatabaseData(vaultUuid)
          let readonly = true
          try { const w = await handle.createWritable(); await w.abort(); readonly = false } catch {}
          opened.push({
            handle, name: info?.name || handle.name,
            filename: handle.name, readonly,
            items: items.map(i => ({ ...i, vaultUuid })),
            uuid: vaultUuid,
          })
        } catch {
        } finally {
          secondaryPassword = ''
        }
      }
      secondaryVaults.set(opened)
    } catch {}
  }

  async function probeWriteAccess(handle) {
    try {
      const w = await handle.createWritable()
      await w.abort()
      return true
    } catch {
      return false
    }
  }

  function switchFile() {
    fileHandle = null; fallbackFile = null; rememberedName = null; password = ''; enrollOnUnlock = false; error = ''; mode = 'landing'
    secondaryVaults.set([])
  }

  async function handleFileMissing() {
    try {
      const handles = (await idbGet('recentHandles')) ?? []
      await idbSet('recentHandles', handles.filter(h => h.handle?.name !== fileHandle?.name))
    } catch {}
    fileHandle = null; password = ''; enrollOnUnlock = false; mode = 'landing'
    error = 'Vault file not found — it may have been moved or deleted.'
  }
</script>

{#if !supportsFilePicker}
  <input bind:this={fileInputEl} type="file" accept=".psafe3,.dat" style="display:none" onchange={onFileInputChange} />
{/if}

{#if mode === 'landing'}
  <div class="start-landing">
    <div class="start-mark">
      <img src="{import.meta.env.BASE_URL}icon.svg" alt="Portpass" style="width:80px;height:80px" />
    </div>
    <div class="start-title">Portpass</div>
    <div class="start-sub muted">Your passwords, on your device.</div>

    {#if error}<div class="unlock-error">{error}</div>{/if}

    <div class="start-actions">
      {#if supportsFilePicker}
        <button class="btn btn-primary" onclick={pickFile}>Open vault file</button>
      {:else}
        <button class="btn btn-primary" onclick={pickFileFallback}>Open vault file</button>
        <div class="muted" style="font-size:12px;text-align:center;margin-top:4px">Read-only — your browser can't save changes back to the file</div>
      {/if}
    </div>

    <div class="start-create muted">
      No vault yet?
      <button onclick={() => { mode = 'creating'; error = ''; password = '' }}>Create one</button>
    </div>
  </div>

{:else if mode === 'unlock'}
  <div class="unlock-screen">
    <div class="unlock-stack">
      <div class="unlock-mark">
        <img src="{import.meta.env.BASE_URL}icon.svg" alt="Portpass" style="width:64px;height:64px" />
      </div>
      <div class="unlock-vault">{(fallbackFile ?? fileHandle)?.name ?? rememberedName ?? 'Vault'}</div>
      <div class="unlock-sub" class:muted={!busy} class:unlock-busy={busy}>
        {busy ? 'Unlocking…' : isPopup ? 'Unlock to use Autofill' : 'Vault is locked'}
      </div>
      {#if fallbackFile && !busy}
        <div class="muted" style="font-size:12px">Read-only (your browser can't save changes)</div>
      {/if}

      {#if busy}
        <div class="unlock-shimmer-wrap"><div class="unlock-shimmer"></div></div>
        <div class="unlock-hint muted">Your vault uses strong encryption — this takes a moment.</div>
      {/if}

      {#if biometricEnrolled}
        <button class="btn btn-biometric" disabled={busy} onclick={unlockBiometric}>
          <Icon name="face-id" size={22}/>
          <span>Unlock with biometric/PIN</span>
        </button>
        <div class="unlock-or muted">or use master password</div>
      {/if}

      <div class="unlock-pw">
        <input
          type={showPw ? 'text' : 'password'}
          bind:value={password}
          placeholder="Master password"
          onkeydown={e => { if (e.key === 'Enter' && password) unlock() }}
          use:focusOnMount={!biometricEnrolled}
        />
        <button class="icon-btn-flat" onclick={() => showPw = !showPw} aria-label="Toggle password visibility">
          <Icon name={showPw ? 'eye-off' : 'eye'} size={18}/>
        </button>
      </div>

      {#if biometricAvailable && !biometricEnrolled}
        <label class="unlock-biometric-opt">
          <input type="checkbox" bind:checked={enrollOnUnlock} disabled={busy} />
          <span>Enable biometric/PIN unlock</span>
        </label>
      {/if}

      {#if error}<div class="unlock-error">{error}</div>{/if}

      <button class="btn btn-primary" disabled={!password || busy} onclick={unlock}>
        {busy ? 'Unlocking…' : 'Unlock'}
      </button>

      <button class="btn-text muted" style="margin-top:auto" onclick={switchFile}>
        Open a different vault
      </button>
      <div class="unlock-version muted">Portpass {appVersion}</div>
    </div>
  </div>

{:else}
  <!-- creating -->
  <div class="unlock-screen">
    <div class="unlock-stack">
      <div class="unlock-mark">
        <img src="{import.meta.env.BASE_URL}icon.svg" alt="Portpass" style="width:64px;height:64px" />
      </div>
      <div class="unlock-vault">New vault</div>
      <div class="unlock-sub muted">Choose a master password</div>

      <div class="unlock-pw">
        <input
          type={showPw ? 'text' : 'password'}
          bind:value={password}
          placeholder="Master password"
          onkeydown={e => { if (e.key === 'Enter' && password) create() }}
          use:focusOnMount
        />
        <button class="icon-btn-flat" onclick={() => showPw = !showPw} aria-label="Toggle password visibility">
          <Icon name={showPw ? 'eye-off' : 'eye'} size={18}/>
        </button>
      </div>

      {#if error}<div class="unlock-error">{error}</div>{/if}

      <button class="btn btn-primary" disabled={!password || busy} onclick={create}>
        {busy ? 'Creating…' : 'Create vault'}
      </button>

      <button class="btn-text muted" style="margin-top:auto" onclick={switchFile}>Cancel</button>
    </div>
  </div>
{/if}
