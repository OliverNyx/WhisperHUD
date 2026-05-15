# Developer Notes

## Setup

```bash
git clone https://github.com/OliverNyx/WhisperHUD.git
cd WhisperHUD
./install.sh
```

## Tests

```bash
make test
```

## Lint

```bash
make lint
```

## Optional extras

```bash
cd whisper-hud
source venv/bin/activate
pip install -e ".[whisper-local]"
pip install -e ".[parakeet]"
```
