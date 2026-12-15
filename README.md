# Python Lab – GitHub Codespaces template

Ready-to-use template with Python 3.12, pip, pytest, and the VS Code Python and Pylance extensions.

## Start (students)
1. Click **Use this template** → **Create a new repository**.
2. Name it `python-lab-ROLLNO` (your roll number), visibility **Public**, then **Create repository**.
3. In your new repo: **Code** → **Codespaces** → **Create codespace on main**. Wait 3–5 minutes for the first build.
4. In the terminal, check the setup:

```bash
python --version
pip --version
python -c "import numpy, pandas; print('libraries OK')"
pytest --version
```

5. Run the starter program:

```bash
python labs/hello.py
```

6. Save your work:

```bash
git add . && git commit -m "Add Lab 1" && git push
```

See the Student Guide PDF from your faculty for the full lab steps.
