<<<<<<< HEAD
=======



>>>>>>> feature1
# Initialize a Git Repository with Python

Use Python's `subprocess` module to run Git initialization commands:

```python
import subprocess

<<<<<<< HEAD
=======
# NEW LINE
>>>>>>> feature1

def run_init_command(directory: str) -> None:
    subprocess.run(["git", "init"], cwd=directory, check=True)


run_init_command(".")
```
<p>This is a New Button (button)<p>
<p>New Change in feature1 (button)<p>
<p>New Change (dropdown)<p>