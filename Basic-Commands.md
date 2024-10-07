# Frontend

## Install nodejs  
```
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

## Install dependencies with npm 
```
cd frontend
npm install
```

## Execute frontend project
```
npm run dev
```

## Run frontend linter 
```
npm run lint
```

# Backend

## Install dependencies
```
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
## Execute backend project
```
python app.py
```

## Run backend linter 
```
autopep8 --in-place --recursive --exclude venv,__pycache__ .
flake8 --config=.flake8 .
```