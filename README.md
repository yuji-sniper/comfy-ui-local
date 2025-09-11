```sh
$ uv venv --python 3.12
$ uv pip install -r requirements.txt
$ uv run python main.py --force-fp16 --fp16-vae --fp16-unet --enable-cors-header "http://localhost:3000"
```
