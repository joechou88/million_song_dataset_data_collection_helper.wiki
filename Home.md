## 在 VS Code Terminal 執行流程

### 1️⃣ 複製專案到本地端
```bash
git clone https://github.com/joechou88/million_song_dataset_data_collection_helper.git
```

### 2️⃣ 移動到目標資料夾裡
```bash
cd Million_Song_Dataset
```

### 3️⃣ 開始修改程式

### 4️⃣ 暫存所有程式變更
```bash
git add .
```

### 5️⃣ 填寫變更訊息
```bash
git commit -m "本次重要變更摘要"
```

### 6️⃣ 將變更推送到 GitHub
```bash
git push origin master
```

### 🔄 下次再修改程式前（建議先同步遠端）
先把 GitHub 上的最新變更拉下來，可降低 conflict 發生機率
```bash
git pull origin master
```