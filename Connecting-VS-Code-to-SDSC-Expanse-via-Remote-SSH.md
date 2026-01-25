# Connecting VS Code to SDSC Expanse via Remote SSH

This guide was generated based on some troubleshooting I did with Claude Opus 4.5. It explains how to set up VS Code Remote SSH to work with SDSC Expanse compute nodes. An alternative solution is described in the piv-liteflownet-pytorch wiki, involving installing an older version of VS-Code that uses a less memory-intensive version of VS-Code server. But that solution stopped working for me on my Mac, so I have now opted for this solution, which should hopefully not break when VS-Code updates. I don't seem to be able to turn off updates, possibly because of URI security requirements. I can set updates to "none" in VS Code settings, but it doesn't do anything.

## The Problem

VS Code Remote SSH cannot connect directly to Expanse login nodes. The VS Code Server requires more memory than the login nodes allow, resulting in errors like:

```
RangeError: WebAssembly.instantiate(): Out of memory: Cannot allocate Wasm memory for new instance
```

Even if installation succeeds, the server crashes immediately due to memory limits.

## The Solution

Connect to **compute nodes** instead of login nodes. Compute nodes have sufficient memory for VS Code Server. We use:

- **SSH keys** for passwordless authentication
- **ControlMaster** to reuse authenticated connections
- **ProxyJump** to route through the login node to reach compute nodes

---

## Prerequisites

- macOS or Linux workstation
- VS Code with the [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) extension installed
- An active SDSC Expanse allocation

---

## Setup Steps

### Step 1: Generate an SSH Key (if needed)

Check if you already have a key:

```bash
ls -la ~/.ssh/id_*.pub
```

If no key exists, generate one:

```bash
ssh-keygen -t ed25519 -C "your-description"
```

Press Enter to accept defaults. You can optionally set a passphrase.

### Step 2: Copy Your SSH Key to Expanse

```bash
ssh-copy-id your-username@login.expanse.sdsc.edu
```

Enter your password and TOTP code when prompted.

### Step 3: Create the SSH Sockets Directory

```bash
mkdir -p ~/.ssh/sockets
```

### Step 4: Configure SSH

Edit your SSH config file:

```bash
nano ~/.ssh/config
```

Add the following (replace `your-username` with your actual Expanse username):

```
Host expanse
    HostName login.expanse.sdsc.edu
    User your-username
    ControlMaster auto
    ControlPath ~/.ssh/sockets/expanse
    ControlPersist 4h

Host exp-*
    HostName %h
    User your-username
    ProxyJump expanse
```

Save and exit (Ctrl+O, Enter, Ctrl+X).

### Step 5: Set Correct Permissions

```bash
chmod 600 ~/.ssh/config
```

---

## Daily Workflow

### 1. Establish the Control Connection

Open a terminal and connect to Expanse:

```bash
ssh expanse
```

Enter your password and TOTP code. **Keep this terminal open** — it maintains the authenticated session that other connections will reuse.

### 2. Start an Interactive Job

In the same terminal (now on Expanse), request a compute node:

```bash
srun --partition=shared --pty --account=YOUR_ALLOCATION --nodes=1 --ntasks-per-node=1 --mem=8G --time=04:00:00 --wait=0 --export=ALL /bin/bash
```

Replace `YOUR_ALLOCATION` with your actual allocation name.

> **Tip:** To find your allocation name, run:
> ```bash
> sacctmgr show associations user=$USER format=account%20
> ```

### 3. Note the Compute Node Hostname

Once the job starts, run:

```bash
hostname
```

You'll see something like `exp-3-49`. Note this name.

### 4. Connect VS Code

1. Open VS Code
2. Open the Command Palette (Cmd+Shift+P on macOS, Ctrl+Shift+P on Linux)
3. Select **Remote-SSH: Connect to Host...**
4. Enter the compute node hostname (e.g., `exp-3-49`)

VS Code will connect through the login node and install the server on the compute node.

---

## Useful Commands

### Check Your Running Jobs

```bash
squeue -u $USER
```

### Check Remaining Job Time

```bash
squeue -u $USER -o "%.18i %.9P %.8j %.8u %.2t %.10M %.10L %.6D %R"
```

### Cancel a Job

```bash
scancel JOB_ID
```

### Verify Control Socket Exists

```bash
ls -la ~/.ssh/sockets/
```

### Test Compute Node Connection (from local machine)

```bash
ssh exp-3-49  # Should connect without password prompt
```

---

## Troubleshooting

### VS Code times out when connecting

- **Verify the control socket exists:** Run `ls ~/.ssh/sockets/` and confirm you see an `expanse` socket file
- **Verify the job is still running:** Run `squeue -u $USER` on Expanse
- **Test SSH manually:** In a new terminal, run `ssh exp-X-XX` (your compute node) — it should connect instantly without prompts

### "Connection refused" errors

The compute node job may have ended. Start a new job and connect to the new node.

### Still prompted for password/TOTP

Your SSH key may not be properly installed. Re-run:

```bash
ssh-copy-id your-username@login.expanse.sdsc.edu
```

### Control socket not being created

Check permissions on the sockets directory:

```bash
chmod 700 ~/.ssh/sockets
```

---

## How It Works

```
┌─────────────┐      ┌─────────────────┐      ┌──────────────────┐
│  Your Mac   │ ───▶ │  Login Node     │ ───▶ │  Compute Node    │
│  (VS Code)  │      │  (ProxyJump)    │      │  (VS Code Server)│
└─────────────┘      └─────────────────┘      └──────────────────┘
                            │
                    ControlMaster keeps
                    this connection open
```

1. **ControlMaster** maintains a persistent authenticated connection to the login node
2. **ProxyJump** routes compute node connections through the login node
3. **VS Code Server** runs on the compute node, which has sufficient memory

---

## Notes

- The control connection persists for 4 hours (`ControlPersist 4h`). After that, you'll need to re-authenticate.
- If you close the initial `ssh expanse` terminal, existing connections continue working until ControlPersist expires.
- Compute node hostnames change with each job — always check `hostname` after starting a new job.
- Remember to request enough time for your work session when starting the job.