# rocmp

`rocmp` is a small wrapper around `rocm-smi --showpids` that:

- converts **VRAM USED** to a human-readable format
- removes blank lines at the top of the output

## Files

- `rocmp` — executable wrapper script

## Install

Create `~/bin` if it does not already exist:

```bash
mkdir -p ~/bin
```

Copy the script into place:

```bash
cp rocmp ~/bin/rocmp
chmod +x ~/bin/rocmp
```

## Add `~/bin` to your `PATH`

### Bash

Append this line to `~/.bashrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

Then reload your shell config:

```bash
source ~/.bashrc
```

### Zsh

Append this line to `~/.zshrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

Then reload your shell config:

```bash
source ~/.zshrc
```

## Verify

Check that the command resolves from `~/bin`:

```bash
which rocmp
```

You should see:

```bash
/home/your-user/bin/rocmp
```

Run it:

```bash
rocmp
```

## Notes

- This wrapper calls `rocm-smi --showpids` underneath.
- It assumes each process row is in the form:

```text
PID  PROCESS NAME  GPU(s)  VRAM USED  SDMA USED  CU OCCUPANCY
```

- If a future `rocm-smi` version changes that layout, the parsing logic may need to be adjusted.
