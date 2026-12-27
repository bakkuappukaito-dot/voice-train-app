# 声の学習アプリ（Voice Train・スマホ用）

`index.html` 1ファイルだけのWebアプリです。スマホのブラウザからRunPodのメディア用エンドポイント（media-worker）へ直接ジョブを送り、サンプル音声から声を学習して、学習済みの声の一覧・テスト生成・削除ができます。Wan動画生成アプリ・顔交換アプリとは別の単体アプリです（設定・サンプルの保存場所も別です）。

公開URL: https://bakkuappukaito-dot.github.io/voice-train-app/

> ⚠ **本人の同意がある声だけを学習してください。** 本人の同意を得ていない人の声を学習したり、生成した声をなりすまし・誤解を招く用途に使ったりしないでください。

## 使い方

1. スマホで公開URLを開き、パスワードを入力する
2. ⚙️設定にRunPod APIキーを入力する（エンドポイントIDはメディア用が既定で入っています。他のアプリとは別保存なので、こちらにも入力が必要です）
3. 「1. サンプル音声」で音声ファイルを複数選ぶ（1件1〜30秒、合計30秒以上・10分以下）。動画ファイル（mp4 / mov / webm等）を選ぶと、ブラウザ内で音声だけを抽出してwav化し、そのままサンプルとして追加できます（30秒を超える動画は冒頭30秒だけ切り取るか確認します）。各サンプルに、実際に喋っている内容の書き起こしを正確に入力する
4. 「2. 学習する」で声の名前とエポック数（既定8）を決めて「学習を開始する」
5. 学習が終わると「3. 学習済みの声」に自動で一覧が表示されます。各声にセリフを入れて「テスト生成する」で再生・wavダウンロード、不要な声は「削除」で消せます

ホーム画面に追加するとアプリのように開けます。

- Android（Chrome）: メニュー（︙）→「ホーム画面に追加」
- iPhone（Safari）: 共有ボタン →「ホーム画面に追加」

## 仕様メモ

- 学習済みの声はRunPod側のネットワークボリュームに保存されます（`save_to_volume: true`）。この端末には保存されません
- サンプル音声と書き起こしはこの端末内（IndexedDB）にだけ保存され、再読み込み後も復元されます。学習開始時のみRunPodへ送信されます
- 動画からの音声抽出はWebAudio（`decodeAudioData`）でブラウザ内だけで行い、モノラル32kHzのwavに変換します。抽出のためにサーバーへ送信することはありません。mkv / avi等、ブラウザで読み取れない形式・コーデックや音声トラックのない動画はエラーになります
- APIキーはこの端末のブラウザ内（localStorage）にだけ保存され、RunPod以外へ送信されません
- 学習中にアプリを閉じたり再読み込みしても、ジョブはRunPod側で続きます。戻ってくると自動で状態確認を再開します。ただし**自動キャンセル（2時間）は画面が開いている間だけ**働きます
- 一覧の取得・削除・テスト生成もそれぞれRunPodジョブとして実行され、少しだけ課金されます。ワーカー起動待ちで数分かかることもあります
- 送信サイズ（base64込み）が10MiBを超えると警告を表示します。短い・小さい音声（mp3等）にすると軽くなります
- 残高は日本円を主表示し、ドルを併記します（為替は起動時に自動取得、⚙️設定で手動上書きも可能）

## ワーカー側の契約（media-worker）

すべてメディア用エンドポイントへ `POST /v2/{endpoint}/run` で送信し、`/status/{jobId}` でポーリング、`/cancel/{jobId}` でキャンセルします。

| 操作 | input | output |
| --- | --- | --- |
| 学習 | `{mode:"tts_train", samples:[{audio_base64,text}], language:"ja", epochs, voice_name, save_to_volume:true}` | `{voice_id, name, sizes, epochs, duration_sec, total_audio_sec, num_samples, warnings, saved}` |
| 一覧 | `{mode:"voice_list"}` | `{voices:[{voice_id,name,created_at,language,...}], volume_available}` |
| 削除 | `{mode:"voice_delete", voice_id}` | `{deleted:true, ...}` |
| テスト生成 | `{mode:"tts_clone", voice_id, text, language:"ja"}` | `{audio, sample_rate, duration_sec, voice_id}`（audioはbase64 wav） |

エラー時は `{error}` が返る前提で表示します。

## GitHub Pagesへのデプロイ（新しいリポジトリ）

`gh` CLIが使える場合（このフォルダで実行）:

```bash
cd voice-train-app
git init -b main
git add index.html README.md
git commit -m "Add voice-train app"
gh repo create voice-train-app --public --source=. --remote=origin --push
gh api --method POST "repos/{owner}/voice-train-app/pages" -f "source[branch]=main" -f "source[path]=/"
```

- `{owner}` は自分のGitHubユーザー名に置き換えてください（`gh api user --jq .login` で確認できます）
- 数分後、`https://<ユーザー名>.github.io/voice-train-app/` で開けるようになります
- Pages有効化のコマンドが失敗したら、リポジトリの Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `(root)` にして保存してください
