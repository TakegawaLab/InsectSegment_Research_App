# ベースイメージ: Python 3.9（MAPHISの動作実績あり）
FROM python:3.9-slim

# システム依存ライブラリのインストール
RUN apt-get update && apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgomp1 \
    wget \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Pythonライブラリのインストール
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# SAMのインストール（GitHubから直接）
RUN pip install --no-cache-dir git+https://github.com/facebookresearch/segment-anything.git

# PyTorch（CPU版、サイズ節約のため）
# GPU使用時は以下をコメントアウトし、GPU版に差し替えること
RUN pip install --no-cache-dir torch torchvision --index-url https://download.pytorch.org/whl/cpu

# アプリケーションコードのコピー
COPY main.py .

# SAMモデルファイルのダウンロードスクリプト
# （READMEのGoogle DriveリンクからDLしてローカルに置くか、以下のHuggingFace版を使う）
RUN wget -q https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth \
    -O sam_vit_b_01ec64.pth || echo "SAM download skipped (place manually)"

# ログ保存ディレクトリ
RUN mkdir -p logs

# ポート公開
EXPOSE 8000

# アプリ起動
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
