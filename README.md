


# Initialize a Git Repository with Python

Use Python's `subprocess` module to run Git initialization commands:

```python
import subprocess

# NEW LINE

def run_init_command(directory: str) -> None:
    subprocess.run(["git", "init"], cwd=directory, check=True)


run_init_command(".")
```
<p>New Change (dropdown)<p>

