# Unison Splash Heads

Две зацикленные анимации для заставки Unison. В каждой пять персонажей, смена происходит в ракурсе со спины. Оба ролика длятся 16 секунд, размер кадра 480 × 480.

| Версия | Готовый ролик | Исходники |
| --- | --- | --- |
| Мужская, 120 FPS | [MP4](https://github.com/UnisonAI/unison-splash-heads/releases/download/v1.0.0/male-five-heads-120fps.mp4) | [Remotion и PNG-ракурсы](https://github.com/UnisonAI/unison-splash-heads/releases/download/v1.0.0/male-remotion-source.zip) |
| Женская, 60 FPS | [MP4](https://github.com/UnisonAI/unison-splash-heads/releases/download/v1.0.0/female-five-heads-60fps.mp4) | [Скрипты Python](https://github.com/UnisonAI/unison-splash-heads/releases/download/v1.0.0/female-python-source.zip) и [архив исходных PNG](https://github.com/UnisonAI/unison-splash-heads/releases/download/v1.0.0/female-input-frames.zip) |

## Мужская версия

Распакуйте `male-remotion-source.zip`. В папке `male` установите зависимости через `npm ci`. Откройте композицию командой `npm run studio`, проверьте тайминги через `npm run verify` или экспортируйте MP4 через `npm run render`.

## Женская версия

Распакуйте `female-python-source.zip` и `female-input-frames.zip` в одну папку. В `female/v3-frames` должны оказаться 480 исходных PNG. Для сборки понадобятся Python 3 и FFmpeg с кодеком libx264.

```sh
cd female
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python process_female_v11.py
python interpolate_female_60fps.py
ffmpeg -framerate 60 -i female-v12-60fps-frames/%04d.png -c:v libx264 -crf 16 -pix_fmt yuv420p -movflags +faststart female-five-heads-60fps.mp4
```

Геометрия в кадре стилизована под 3D-сетку. Исходники состоят из растровых ракурсов и кадров, а также кода композиции и обработки.
