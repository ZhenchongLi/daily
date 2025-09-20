# Ubuntu 中配置 Rime 输入法完整指南

Rime（中州韵）是一个优秀的开源中文输入法引擎，具有高度可定制性和强大的功能。本文将详细介绍如何在 Ubuntu 系统中安装和配置 Rime 输入法。

## 1. 安装 Rime 输入法

### 1.1 安装 IBus-Rime

```bash
# 更新包列表
sudo apt update

# 安装 IBus-Rime
sudo apt install ibus-rime

# 或者安装 Fcitx5-Rime（推荐新版本系统）
sudo apt install fcitx5-rime
```

### 1.2 配置输入法框架

**对于 IBus（Ubuntu 默认）：**
```bash
# 重启 IBus
ibus restart

# 添加 Rime 到输入法列表
ibus-setup
```

1. 打开「设置 > 地区与语言」，在「输入源」中点击 `+`，搜索并添加「中州韵」或「Chinese (Intelligent Pinyin - Rime)」。
2. 完成后选择 Rime 为默认输入法，必要时注销或重新登录以确保生效。

**对于 Fcitx5：**
```bash
# 安装 Fcitx5
sudo apt install fcitx5 fcitx5-configtool fcitx5-chinese-addons

# 配置环境变量
echo 'export GTK_IM_MODULE=fcitx' >> ~/.profile
echo 'export QT_IM_MODULE=fcitx' >> ~/.profile
echo 'export XMODIFIERS=@im=fcitx' >> ~/.profile

# 设定默认输入法框架
im-config -n fcitx5
```

> 建议：首次配置后注销一次或重启系统，使环境变量和默认输入法生效。若使用 Wayland 会话，可改为在 `~/.pam_environment` 中写入上述变量，或通过「语言与区域」界面启用 Fcitx。若 `.profile` 已存在这些变量，可手动编辑避免重复追加。

随后运行 `fcitx5-configtool`，在「输入法」页签中点击 `+` 号，启用「Rime」并将其移动到列表顶端。如果未找到 Rime，确认已注销并重新登录或执行 `fcitx5 -r` 后再试。

## 2. 基础配置

### 2.1 创建配置目录

```bash
# IBus-Rime 配置目录
mkdir -p ~/.config/ibus/rime

# Fcitx5-Rime 配置目录
mkdir -p ~/.local/share/fcitx5/rime
```

### 2.2 基本配置文件

创建 `default.custom.yaml`：

```yaml
patch:
  schema_list:
    - schema: luna_pinyin          # 朙月拼音
    - schema: luna_pinyin_simp     # 朙月拼音·简化字
    - schema: luna_pinyin_tw       # 朙月拼音·臺灣正體
    - schema: terra_pinyin         # 地球拼音
    - schema: bopomofo             # 注音
    - schema: bopomofo_tw          # 注音·臺灣正體
    - schema: cangjie5             # 倉頡五代
    - schema: stroke               # 五筆畫
    - schema: wubi86               # 五筆86

  switcher:
    hotkeys:
      - Control+grave            # Ctrl + `
      - Control+Shift+grave      # Ctrl + Shift + `
      - F4

  menu:
    page_size: 9                 # 候選詞數量

  ascii_composer:
    good_old_caps_lock: true     # 若為 true，則在英文狀態下保持大寫鎖定
    switch_key:
      Shift_L: inline_ascii      # 左 Shift 切換中英文
      Shift_R: commit_text       # 右 Shift 上屏原始字符
      Control_L: noop            # 左 Ctrl 無操作
      Control_R: noop            # 右 Ctrl 無操作
```

### 2.3 拼音方案配置

創建 `luna_pinyin.custom.yaml`：

```yaml
patch:
  translator/dictionary: luna_pinyin.extended

  # 模糊音配置
  'speller/algebra':
    - erase/^xx$/                      # 刪除 xx
    - derive/^([jqxy])u$/$1v/          # ju -> jv, qu -> qv, xu -> xv, yu -> yv
    - derive/^([aoe])([ioun])$/$1$1$2/ # ao -> aao, ai -> aai, ou -> oou
    - derive/([aoe])([ioun])$/$1$1$2/  # 模糊音：如 hao -> haao
    - derive/^([zcsr])h/$1/            # zh -> z, ch -> c, sh -> s, rh -> r
    - derive/^([zcsr])([^h])/$1h$2/    # z -> zh, c -> ch, s -> sh, r -> rh
    - derive/([nl])([uve])$/$1$1$2/    # nv -> nnv, lv -> llv, nu -> nnu, lu -> llu
    - derive/([aoeiu])ng$/$1gn/        # ang -> agn, eng -> egn, ing -> ign, ong -> ogn, ung -> ugn
    - derive/([dtngkhrzcs])o(u|ng)$/$1o/  # do -> dou, to -> tou, etc.
    - derive/ong$/on/                  # ong -> on
    - derive/ao$/oa/                   # ao -> oa
    - derive/([iu])a(o|ng?)$/a$1$2/    # iao -> aio, iang -> aing, uan -> aun, uang -> aung
```

## 3. 高級配置

### 3.1 詞庫擴展

下載擴展詞庫：

根據使用的框架進入配置目錄：

- IBus-Rime：
  ```bash
  cd ~/.config/ibus/rime
  ```
- Fcitx5-Rime：
  ```bash
  cd ~/.local/share/fcitx5/rime
  ```

```bash
# 下載擴展詞庫（以朙月拼音為例）
wget https://github.com/rime-aca/dictionaries/raw/master/luna_pinyin.dict.yaml
wget https://github.com/rime-aca/dictionaries/raw/master/luna_pinyin.extended.dict.yaml
```

### 3.2 皮膚主題配置

Ubuntu 使用的 IBus 或 Fcitx5 前端不會讀取 Windows 版 Weasel 的主題檔。想調整外觀，可直接在輸入法框架中修改：

- IBus：依賴桌面主題，輸入法候選窗外觀跟隨 GNOME/KDE。
- Fcitx5：
  ```bash
  sudo apt install fcitx5-material-color
  fcitx5-configtool  # 在「附加組件 > 主題」中選擇或自訂
  ```

若需跨平台同步（含 Windows），可在對應平台建立 `weasel.custom.yaml` 使用以下示例：

```yaml
patch:
  style:
    color_scheme: google
    horizontal: true
    inline_preedit: false
    display_tray_icon: false

  preset_color_schemes:
    google:
      name: 谷歌
      author: rime
      text_color: 0x666666
      back_color: 0xffffff
      border_color: 0xe0e0e0
      hilited_text_color: 0x000000
      hilited_back_color: 0xd4edfc
      hilited_candidate_text_color: 0x000000
      hilited_candidate_back_color: 0xd4edfc
      candidate_text_color: 0x000000
      comment_text_color: 0x999999
```

### 3.3 快捷鍵配置

創建 `key_bindings.custom.yaml`：

```yaml
patch:
  key_binder/bindings:
    - { when: composing, accept: Tab, send: Escape }
    - { when: composing, accept: Control+a, send: Home }
    - { when: composing, accept: Control+e, send: End }
    - { when: composing, accept: Control+d, send: Delete }
    - { when: composing, accept: Control+k, send: Shift+End, send: Delete }
    - { when: composing, accept: Control+h, send: BackSpace }
    - { when: composing, accept: Control+g, send: Escape }
    - { when: composing, accept: Control+bracketleft, send: Escape }
    - { when: has_menu, accept: minus, send: Page_Up }
    - { when: has_menu, accept: equal, send: Page_Down }
```

## 4. 部署和使用

### 4.1 重新部署

每次修改配置後都需要重新部署：

```bash
# IBus-Rime
ibus-daemon -drx

# Fcitx5-Rime
fcitx5 -r
```

或者在輸入法設置中點擊「重新部署」。

### 4.2 常用快捷鍵

- `Ctrl + grave`：輸入法選單
- `Ctrl + Shift + F`：繁簡切換
- `Ctrl + Shift + H`：字符集切換
- `F4`：輸入法選單（部分配置）

### 4.3 用戶詞典

Rime 會自動學習用戶習慣，用戶詞典位於：
```
# IBus-Rime
~/.config/ibus/rime/luna_pinyin.userdb
# Fcitx5-Rime
~/.local/share/fcitx5/rime/luna_pinyin.userdb
```

## 5. 常見問題解決

### 5.1 輸入法無法啟動

```bash
# 檢查 IBus 狀態
ps aux | grep ibus

# 重啟 IBus
killall ibus-daemon
ibus-daemon -drx

# 若使用 Fcitx5，檢查並重啟
ps aux | grep fcitx5
fcitx5-remote -r || fcitx5 -r
# 若仍無法啟動，執行診斷工具查看原因
fcitx5-diagnose | less
```

### 5.2 配置不生效

1. 檢查 YAML 語法是否正確
2. 確保文件保存為 UTF-8 編碼
3. 重新部署輸入法

### 5.3 候選詞不顯示

檢查詞庫文件是否正確下載：
```bash
ls ~/.config/ibus/rime/*.dict.yaml 2>/dev/null
ls ~/.local/share/fcitx5/rime/*.dict.yaml 2>/dev/null
```

## 6. 進階技巧

### 6.1 自定義短語

在正在使用的配置目錄中創建 `custom_phrase.txt`（例如 `~/.config/ibus/rime/` 或 `~/.local/share/fcitx5/rime/`）：
```
今天	jt	1
明天	mt	1
你好	nh	1
```
保存後重新部署輸入法即可生效。

### 6.2 Emoji 支持

在 `luna_pinyin.custom.yaml` 中添加：
```yaml
patch:
  'engine/filters/@before 0': emoji_suggestion
  emoji_suggestion:
    opencc_config: emoji.json
    option_name: emoji_suggestion
    tips: all
```

### 6.3 同步設置

使用 Git 管理配置（示例以 IBus 路徑為例，Fcitx5 請改為 `~/.local/share/fcitx5/rime`）：
```bash
cd ~/.config/ibus/rime
git init
git add .
git commit -m "Initial Rime configuration"
```

## 總結

Rime 輸入法提供了極大的自定義空間，通過合理配置可以獲得非常好的輸入體驗。建議新用戶先使用默認配置，熟悉後再根據個人需求進行定制。

記住每次修改配置後都要重新部署才能生效，遇到問題時可以查看日誌文件：
```bash
# IBus-Rime
tail -f ~/.config/ibus/rime/rime.log
# Fcitx5-Rime
tail -f ~/.local/share/fcitx5/rime/rime.log
```

通過不斷調整和優化，你將擁有一個完全符合個人習慣的強大中文輸入法。
