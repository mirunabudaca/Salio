# Salio

Salio aims to predict where people look when viewing an image. The planned model will generate a heatmap highlighting the areas most likely to attract attention.

The project is in early development. You can set up and verify the Python environment now.

## Setup on Windows

Install Git and Python 3.12. Open PowerShell in the folder where you want to clone Salio.

```powershell
git clone https://github.com/mirunabudaca/Salio.git
cd Salio
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

These commands use the virtual environment directly, so activation is optional. Leave the values in `.env` blank for this check.

## Verify the installation

```powershell
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "import numpy, pandas, cv2, matplotlib, dotenv; print('Salio setup OK')"
```

You should see `No broken requirements found.` followed by `Salio setup OK`.

## License

[MIT](LICENSE)
