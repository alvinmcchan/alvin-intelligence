## 啟動 ComfyUI

```
F:
comfy_minimax_env\Scripts\activate
python -s "F:\comfy_minimax_env\ComfyUI\main.py" --windows-standalone-build --port 9200 --output-directory F:\comfyui\output --input-directory F:\comfyui\input --enable-manager --use-sage-attention
```



ai - pose 
https://ai-pose-gallery.pages.dev/





youtube name : Dollverse
youttube id: dollverse_ai
x name : dollverse
x id : dollverse_ai
https://www.youtube.com/channel/UCDl9Or3sRZ6Ll6Ti3I6GH5g
98 x 98 youtube
2048 x 1152 youtube
it@athenee.com.hk

想做什麼影片?

Ai 美女跳舞, 生活, 日常

給誰看, 誰是觀眾?

男性 18 - 60 歲

國家: 美國, 北歐

他們想要什麼, 想看什麼?

J圖, J片?

-----

提示詞 - 聖誕節
prompts_Christmas.md

提示詞 - 萬聖節
prompts_Halloween.md

Holiday


對手
opponent.md

流程 Process.md

CivitAI civitai.md

### 動作

睇牙醫
食雪糕
轉頭
風吹過頭髮

忍者
護士
精靈
黑魔法師
牧師
弓箭手

### 參考真人

谢尔巴科娃
帕梅拉

### 參考角色, 遊戲, 動畫, 漫畫

お兄さん…おひとりですか?
ゴムをつけてといいましたよね...#1
ゴムをつけてといいましたよね...#2
夜勤病棟
同級生
夜行2
星期一的豐滿
NTR 傳說
墜落玩偶
Mirror 2 : Project x
開頭動畫: OVA ヤリチン家庭教師ネトリ報告 ～ドスケベ巨乳母娘丼～ #1
漫畫: あの、もう1回しませんか...？
用洗腦APP調教清純大小姐的模擬遊戲
甜蜜魅魔之家
哥布林巢穴

### 發行商:

072 Project

# Seedance 2.0 官方提示詞指南深度解讀：6 步公式 + 8 類鏡頭運動 + 完整避坑清單

## Seedance 2.0 提示詞核心要點
| 要點 | 說明 |	重要性 |
| --- | --- | --- |
| 6 步公式 |	主體→動作→環境→鏡頭→風格→約束 |	核心框架 |
| 60-100 詞	簡潔有效，過長反而降質 |	長度控制 |
| 鏡頭與動作分離|	主體運動和鏡頭運動分開描述|	最易忽略|
| 一次改一個變量|	迭代時只調整一個元素|	調優策略|
| 負面提示詞|	明確排除不想要的效果|	避坑關鍵|
| 導演思維|	像導演一樣寫提示詞，不像工程師|	心態轉變|



## Seedance 2.0 提示詞 6 步公式
### 官方推薦的標準提示詞結構
```
[主體]， [動作]， in [環境]， camera [鏡頭運動]， style [風格]， avoid [約束]
```
這個公式的每個部分都有明確的寫法規範：

| 步驟 | 	元素  | 	寫法要求  | 	示例 | 
| ---  | ---  | ---  | ---  | 
| 1. 主體 | 	描述誰/什麼 | 	具體外觀特徵優先	 | "一位穿白色連衣裙的年輕女性" | 
| 2. 動作 | 	描述做什麼 | 	用具體動詞，量化強度 | 	"緩慢轉身，微風吹動裙襬" | 
| 3. 環境 | 	描述在哪裏 | 	包含光線和氛圍	 | "in 黃昏海邊，金色餘暉" | 
| 4. 鏡頭 | 	描述怎麼拍 | 	只寫一個主鏡頭指令 | 	"camera slow push-in" | 
| 5. 風格 | 	描述什麼感覺 | 	具體的影像參考	 | "style cinematic film tone， 35mm" | 
| 6. 約束 | 	描述不要什麼 | 	排除常見問題	 | "avoid jitter and bent limbs" | 


好的提示詞:
```
A skateboarder lands a clean trick in an empty dawn parking lot， 
camera low tracking shot then subtle rise， modern cinematic contrast， 
6 seconds， 16:9， avoid jitter and bent limbs.
```
差的提示詞:
```
cool skateboard video， cinematic， fast， amazing tricks， 
lots of movement， epic style
```

## Seedance 2.0 鏡頭運動完整指南
### 8 類鏡頭運動寫法
鏡頭運動是 Seedance 2.0 提示詞中最能提升視頻品質的元素。官方指南列出了以下支持的鏡頭類型：

| 鏡頭類型 | 英文寫法 | 	效果描述 | 	適用場景 | 
| ---  | ---  | ---  | ---  | 
| 推鏡頭 | 	push-in / dolly in  | 	鏡頭向主體緩慢靠近 | 	特寫強調、情感聚焦 | 
| 拉鏡頭 | 	pull-out / dolly out | 	鏡頭遠離主體展示全景 | 	環境揭示、空間展示 | 
| 橫移 | 	lateral motion / pan | 	鏡頭水平移動 | 	跟蹤主體、場景掃描 | 
| 跟拍 | 	tracking shot / follow	 | 鏡頭跟隨主體移動 | 	運動場景、人物行走 | 
| 環繞 | 	orbit / arc	 | 鏡頭圍繞主體旋轉 | 	產品展示、人物肖像 | 
| 航拍 | 	aerial / drone shot | 	高空俯瞰或鳥瞰 | 	風景、城市、大場面 | 
| 手持 | 	handheld	 | 模擬手持拍攝的微晃 | 	紀錄片風格、真實感 | 
| 固定 | 	fixed / locked-off | 	鏡頭完全不動 | 	主體動作爲焦點 | 


只寫一個主鏡頭指令
```
✅ 正確: camera slow push-in
❌ 錯誤: camera push-in， then pan left， zoom out， orbit around
```

用節奏描述，不用技術參數
```
✅ 正確: slow， smooth， stable， gradual， gentle
❌ 錯誤: 24fps， f/2.8， ISO 800， focal length 85mm
```

鏡頭運動和主體運動分開寫
```
✅ 正確: The dancer spins slowly. Camera holds fixed framing.
❌ 錯誤: spinning camera around a dancing person
```

## Seedance 2.0 鏡頭運動參考速度詞
| 速度 | 關鍵詞 | 	效果 | 
| --- | --- | --- | 
| 極慢  | 	imperceptible， barely | 	幾乎察覺不到的運動 | 
| 緩慢	 | slow， gentle， gradual | 	平滑穩定的運動 | 
| 中速	 | smooth， controlled | 	自然的運動節奏 | 
| 快速	 | dynamic， swift | 	有衝擊力（慎用） | 

⚠️ 重要警告: "fast" 是最容易導致視頻質量下降的關鍵詞。快鏡頭 + 快切換 + 忙碌場景的組合幾乎必然產生抖動和僞影。如果需要快節奏，只選一個元素快。

## Seedance 2.0 風格關鍵詞與光線描述
高效風格關鍵詞

| 風格類別  | 	推薦關鍵詞  | 	效果 | 
| --- | --- | --- | 
| 電影感	 | cinematic， film tone， 35mm	  |  經典電影質感 | 
| 畫質	 | 4K， high detail， sharp | 	高清細節 | 
| 膠片	 | film grain， analog， vintage | 	復古質感 | 
| 色調	 | warm tone， cool palette， desaturated	 | 色彩傾向 | 
| 氛圍	 | moody， dreamy， ethereal	 | 情緒氛圍 | 
| 真實感	 | realistic， natural， documentary | 	寫實風格 | 

## 光線描述——提示詞中最高槓杆的元素
官方指南特別強調：光線描述是所有提示詞元素中對視頻質量影響最大的。

| 光線關鍵詞	 | 效果	 | 示例用法 | 
| --- | --- | --- | 
| golden hour	 | 黃金時刻暖色調	 | "soft golden hour lighting" | 
| rim light	 | 輪廓光 | 	"dramatic rim light against dark bg" | 
| natural light	 | 自然光 | 	"soft natural window light" | 
| neon	 | 霓虹燈	 | "neon-lit rainy street" | 
| backlit	 | 逆光 | 	"backlit silhouette at sunset" | 
| overcast	 | 陰天柔光 | 	"even overcast diffused light" | 

## Seedance 2.0 三種生成模式的提示詞差異
### 文生視頻 （Text-to-Video）
直接用文字描述完整視頻內容，遵循 6 步公式：
```
A lone astronaut walks across an amber desert under 
twin moons， camera slow lateral tracking， cinematic 
sci-fi tone， 8 seconds， 16:9， avoid temporal flicker.
```

### 圖生視頻 （Image-to-Video）
以圖片爲起點，提示詞只需描述運動和變化：
```
Animate the provided image， preserve composition and 
colors， add gentle wind motion to the leaves， camera 
slowly pushes in， keep consistent lighting， 6 seconds.
```

| 要素 |	文生視頻|		圖生視頻|	
| --- | --- | --- | 
| 主體描述 |		必須詳細 |		圖片已包含，可省略|	
| 運動描述 |		完整描述 |		重點，描述動態變化|	
| 構圖保持 |		無需 |		必須強調 preserve|	
| 鏡頭運動 |		靈活 |		與圖片構圖一致|	

### 視頻生視頻 （Video-to-Video）
以視頻爲參考，提示詞描述風格轉換：
```
Transform source clip to anime watercolor style， 
preserve core motion and timing， adjust color palette 
to pastel， keep identity consistent， avoid identity drift.
```

## Seedance 2.0 負面提示詞清單
必加的負面提示詞

| 負面提示詞 | 	排除什麼 | 使用場景 | 
| --- | --- | --- | 
| avoid jitter	 | 畫面抖動 | 	所有視頻 | 
| avoid bent limbs	 | 肢體扭曲 | 	人物視頻 | 
| avoid temporal flicker | 	時間閃爍 | 	長時間視頻 | 
| avoid identity drift	 | 主體特徵漂移 | 	角色一致性 | 
| avoid chaotic composition	 | 構圖混亂 | 	複雜場景 | 

容易導致質量下降的關鍵詞

| 危險關鍵詞 | 	爲什麼危險 | 	替代方案 | 
| --- | --- | --- | 
| fast （不加限定）	 | 導致全面混亂	 | 只讓一個元素"fast" | 
| cinematic （單獨使用）	 | 太模糊無指導性 | 	"cinematic film tone， 35mm， warm" | 
| epic	 | 模型不知道具體指什麼	 | 描述具體的視覺效果 | 
| amazing/beautiful | 	形容詞無實際指導力	 | 用具體的光線和構圖描述 | 
| lots of movement	 | 運動過多導致抖動	 | 描述具體的單一運動 | 

🎯 API 使用建議: 通過 API易 apiyi.com 調用 Seedance 2.0 API 時，提示詞規範完全適用。建議建立團隊級的提示詞模板庫，按場景分類存儲驗證過的優質提示詞，避免每次從零開始。

## Seedance 2.0 提示詞迭代方法論
一次改一個變量法則
官方指南推薦的迭代方法是四步循環：

* 基線生成: 用標準提示詞生成 2-3 個選項
* 單變量調整: 每次只改一個元素（鏡頭 OR 運動強度 OR 風格）
* 質量評分: 按連續性、指令匹配度、後期可用性打分
* 最終選擇: 選擇綜合評分最高的版本
* 核心原則: 一次只改一個變量，才能判斷是哪個改動影響了效果。同時改三個變量，你永遠不知道是哪個起了作用。

提示詞模板三層管理
| 層級 | 	用途 |	特點 |	
| --- | ---  | ---  | 
| 入門模板  |		快速方向驗證  |		短小精確 |	
| 生產模板  |		正式交付使用  |		嚴格的鏡頭和一致性約束  |	
| 兜底模板  |		輸出不穩定時降級  |		極簡化，迴歸基礎  |	






參考資料

REM
Seedance 2 提示詞生成
https://youmind.com/zh-TW/seedance-2-0-prompts

seedance 2.0 提示詞深度使用指南：從零開始成為AI視訊導演（附59套提示詞）
https://hao.cnyes.com/post/232913

AI 视频全能手册！GPT image2 + Seedance 2.0实测：从商业广告到电影大片，10 大场景
https://www.youtube.com/watch?v=NIBSutBMol8

用 Google Gemini 從一張圖生成多格場景或分鏡表（附指令）
https://blog.elielin.com/32814

EvoLinkAI/GPT-Image-2-Seedance2-Workflow
https://github.com/EvoLinkAI/GPT-Image-2-Seedance2-Workflow

GPT Image 2 + Seedance 2.0 Workflow 開源專案介紹
https://www.koc.com.tw/archives/642095

YouMind-OpenLab/awesome-seedance-2-prompts
https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts


Seedance 2.0 官方提示詞指南深度解讀：6 步公式 + 8 類鏡頭運動 + 完整避坑清單
https://help.apiyi.com/zh-hant/seedance-2-0-prompt-guide-video-generation-camera-style-tips-zh-hant.html


Seedance 2.0 官方提示詞指南: 火山引擎官方文檔

鏈接: volcengine.com/docs/82379/2222480
說明: 包含完整的提示詞規範和官方示例
Seedance 2.0 提示詞模板與示例: 社區精選提示詞庫

鏈接: cdance.ai/seedance-2-0-prompt-guide
說明: 包含可直接使用的提示詞模板和效果展示
500+ Seedance 2.0 提示詞合集: 開源提示詞庫

鏈接: github.com/YouMind-OpenLab/awesome-seedance-2-prompts
說明: 涵蓋電影、動畫、廣告、UGC 等多種風格
RunDiffusion Seedance 指南: 實操教程

鏈接: learn.rundiffusion.com/seedance-2-0-prompt-guide
說明: 包含輸入規格和生成模式的詳細說明



www.patreon.com
it@athenee.com.hk
Asdf@2038







