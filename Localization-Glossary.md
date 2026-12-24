# Rail Map Toolkit 八语本地化术语对照表（Localization Glossary）

> 本页为 Rail Map Toolkit 全系应用（`railmapgen.github.io`、`rmg-translate`、`rmg`、`rmp`、`rma`、`rsg`、`rmg-palette`、`rmg-templates`、`rmp-designer`、`rmp-gallery`、`rmt-blog` 等）的跨仓库八语（`zh-Hans`、`zh-Hant`、`en`、`ja`、`ko`、`fr`、`es`、`ru`）UI 术语与产品命名规范。新增或校对翻译时，请严格以本表为准。
>
> **维护约定**：**新增术语**只需直接更新本 Wiki 术语表即可；**修改已有术语译法**时，必须同步更新所有相关仓库以保持全系一致。

---

## 一、本地化总则

1. **以简体中文（`zh-Hans`）为语义锚点**：同一个概念在全系仓库中只保留一套标准译法，避免同一功能在不同应用或弹窗内出现多套称呼。
2. **按语义拆分一词多义**：
   - `Line`：铁路运营线路（线路 / 路綫 / Line / 路線 / 노선 / Ligne / Línea / Линия） ≠ 绘图线段（线段 / 線段 / Line segment / 線分 / 선분 / Segment / Segmento / Сегмент） ≠ 文本行（行 / 行 / Line / 行 / 줄 / Ligne / Línea / Строка） ≠ 描边（描边 / 描邊 / Stroke / 輪郭線 / 윤곽선 / Contour / Trazo / Обводка）。
   - `Item` vs `Project`：列表条目（条目 / 項目 / Item / 項目 / 항목 / Élément / Elemento / Элемент） ≠ 工程项目（项目 / 項目 / Project / 計画 / 프로젝트 / Projet / Proyecto / Проект）。
   - `Work`：画廊/用户创作的作品（作品 / 作品 / Work / 作品 / 작품 / Œuvre / Obra / Работа），不可误译为动词“工作”。
   - `Translate`：坐标平移（平移 / 平移 / Translate / 平行移動 / 평행 이동 / Translater / Trasladar / Сместить） ≠ 语言翻译（翻译 / 翻譯 / Translate / 翻訳 / 번역 / Traduire / Traducir / Перевод）。
   - `Size`：图形物理尺寸（大小 / 大小 / Size / 寸法 / 크기 / Taille / Tamaño / Размер） ≠ 文件容量大小（大小 / 大小 / Size / 容量 / 크기 / Taille / Tamaño / Размер）。
   - `Style`：系统/城市/广播等整体风格（风格 / 風格 / Style / 様式 / 스타일 / Style / Estilo / Стиль） ≠ 绘图元素、线段、文字、图层、具体年份版式/盖板等局部样式（样式 / 樣式 / Style / 様式 / 스타일 / Style / Estilo / Стиль）。
3. **繁体中文（`zh-Hant`）以香港繁体为准**：
   - 采用香港常用字形与词汇：`路綫`、`轉乘`、`產生器`、`上載`、`項目`、`闊度`、`軟件`、`質素`、`月台`、`月台幕門`、`裏`、`檔案`、`設定`、`連結`、`資訊`、`資料`、`儲存`、`開啟`、`預設`、`圖片`（相机拍摄实景照仅在相应语境使用 `相片`）、`圖示`、`選單`、`元件`、`社群`、`復原`、`填滿`、`拖曳`、`貼上`、`剪下`、`目前`、`套用`、`支援`、`建立`、`搜尋`、`檢視`、`伺服器`、`影片`、`音訊`、`範本`、`進階`、`內建`、`相容性`、`合約`、`訊息`、`原始碼`、`儲值`、`命令列`、`欄位`。
   - **`綫` vs `線` 规则**：铁路通名用「**綫**」（`路綫`、`支綫`、`主綫`、`環綫`、`共綫`、`綫網`、`單綫`、`普通綫`、`路綫圖`），纯几何与时间轴用「**線**」（`線段`、`直線`、`虛線`、`實線`、`折線`、`線條`、`連接線`、`連線`、`參考線`、`分割線`、`時間線`、`線層`、`線端形狀`、`基線`）；**专有名词跟随当地习惯**（香港专名用 `綫`，台湾/大陆/日本专名用 `線`，如 `新幹線`、`JR東日本 其他線區`、广州 `1號線`、`貓空纜車步行連接線`）。
   - 第二人称统一用 `你`（正式提示语可用 `您`），禁用 `閣下` 与女性专用 `妳`。
   - 严禁混入简体字（如 `个`、`无`、`从`、`时`、`参`、`宽`、`较`、`将`、`虽`、`这`）或大陆/台湾混搭词（如 `鏈接`、`信息`、`粘貼`、`軟體`、`轉車`、`換乘`、`生成器`、`寬度`、`音頻`）。
4. **日语（`ja`）汉字优先原则**：
   - 除极少数生僻汉字或已约定保留的极高频词外，**统一优先使用常用汉字词**，避免不必要的片假名（如 `調色板`、`画廊`、`部品`、`既定`、`動画`、`文字`、`配置`、`地図`、`寸法`/`容量`、`拡縮率`、`位置補正`、`線分`、`路線`、`路面電車`、`消去`、`取消`、`制御点`、`端形状`、`大師`、`貢献者`、`審査`、`項目`、`経路`、`深圳`、`折り畳む`、`定期契約`、`端末`、`通信量`、`路線網`、`設計`、`見本`、`独自`、`指針`、`任意`、`内容`、`対象`、`構成要素`、`事前設定`、`磁気吸着`、`計画`、`文書`、`資料`、`送信`、`取得`、`接続先`、`利用登録`、`暗証語`、`押下`/`二度押し`、`引き移動`、`事前確認`/`試聴`、`操作一覧`、`図標`、`複写`/`複製`、`階層`/`線層`、`閲覧器`、`応用工具`、`符号`/`番号`、`乗降場`/`乗降場扉`、`駒`/`基準駒`/`毎秒駒数`、`短縮操作`、`一時保管領域`、`要素塊`、`遮蔽`、`記事` 等）。
   - **明确保留的假名词**：`ログイン` / `ログアウト`（登录/登出）、`サイト`（网站，严禁写中文 `網頁`）、`クッキー`（Cookies）、`フィルター`（SVG 滤镜）、`ボタン`（按钮）、`電子メール`（邮箱地址）。
   - **错误区分语境**：系统/运行时错误用 `異常`（`異常番号`、`異常内容`），用户输入/校验错误用 `誤り`。
   - **严禁使用非日语的中文造词或汉字直译**（如 `網頁`、`雲保存`、`本地保存`、`檔案`、`系統書体`、`回線`、`徽章`、`銘柄`、`随意的`）。
   - 中国内地及其他非日本城市的地铁样式统一使用公历年份（如 `2020`、`2021`、`2024`），不使用日本年号（令和）。台北相关样式统一用 `台北捷運`，中国内地地铁用 `地下鉄`、轨道交通用 `軌道交通`（不用 `鉄道交通`）。
5. **韩语（`ko`）规范**：
   - 产品名称统一使用 `철도` 前缀（不混用 `지하철`）。
   - 中国城市地名按韩国国立国语院现行外来语标音规范统一：`상하이`（上海）、`베이징`（北京）、`광저우`（广州）、`선전`（深圳）、`쑤저우`（苏州）、`광둥`（广东）、`충칭`（重庆）、`청두`（成都）、`우한`（武汉）、`타이베이`（台北）、`타이완`（台湾）。
   - 复合词空格保持一致（`환승역`、`일반역`、`기본역`、`종착역`、`미리 보기`、`일시 정지`、`공사 중`），使用半角括号 `()` 与标准引号 `""`/`''`，不使用日式直角引号 `「」` 或中文全角括号 `（）`。
6. **法语（`fr`）、西班牙语（`es`）、俄语（`ru`）规范**：
   - UI 标签、标题、按钮与选项统一采用 **Sentence case（仅首词及专有名词大写）**。
   - **产品名与订阅名完整本地化并展开全称**：不保留未展开的三字母缩写（`RMG`/`RMP`/`RMA`/`RSG`），统一使用下表约定的法/西/俄语产品全称与铁路信号订阅译名（`Voie libre` / `Vía libre` / `Путь свободен`、`Arrêt et avance` / `Parada y avance` / `Остановка и следование`）。
   - **保持语义拆分**：严格区分 `Line`（`Ligne` / `Línea` / `Линия`）与 `Line segment`（`Segment` / `Segmento` / `Сегмент`）、`Item`（`Élément` / `Elemento` / `Элемент`）与 `Project`（`Projet` / `Proyecto` / `Проект`）、`Translate` 坐标平移（`Translater` / `Trasladar` / `Сместить`）与语言翻译（`Traduire` / `Traducir` / `Перевод`）、`Delete`（`Supprimer` / `Eliminar` / `Удалить`）与 `Remove`（`Retirer` / `Quitar` / `Убрать`）。
   - **占位符与标点**：严格保留所有 `{{var}}`、`<1>...</1>`、`%s` 与 `\n`；法语正文按标准排版使用弯引号或 `« »`，俄语标准引号用 `« »`。
7. **通用格式、英文与语言入口**：
   - 语言切换入口按当前界面语言分别本地化显示：`语言` / `語言` / `Language` / `言語` / `언어` / `Langue` / `Idioma` / `Язык`（不再使用固定斜杠拼接串，以适配 8 语及后续更多语言扩展）。
   - 简繁中文与日语中，产品名与相邻中日文正文之间不留多余空格（如 `导入地铁线路图绘制器数据`、`地下鉄路線図画家に書き出し`）。
   - 英文主体采用英式拼写（如 `colour`、`centre`、`grey`）；既有的少数英美拼写混用暂保持稳定，不做无谓改动。
   - 英文 UI 标签、标题、按钮与选项统一采用 **Sentence case（仅首词大写，专有名词、产品/品牌名、语言名、标准缩写及引用的界面按钮名除外）**。
   - 共享基础词条由 `@railmapgen/rmg-translate` 统一提供，各应用直接继承，不重复声明覆盖。
   - 特定彩蛋/测试示例（如 `rma:header.audioTask.exampleZH` 中的 `工口足球场`）是有意设计，校对时保持原样勿改。

---

## 二、产品、服务与第三方品牌名称

> 产品前缀按既有约定保持不变：简中/繁中/日语用「地铁/地鐵/地下鉄」，英语/韩语用「Rail/철도」，法/西/俄语分别采用「plans ferroviaires / planos ferroviarios / схем линий」体系。**所有三字母产品缩写均须展开为对应语言的完整产品名称**并拼接本地化后缀，不得保留未展开的 `RMG`/`RMP`/`RMT`/`RMA`/`RSG`（博客直接本地化为「博客 / 網誌 / Blog / 記事 / 블로그 / Blog / Blog / Блог」，不加前缀）。

| 简体中文（基准） | 繁体中文（香港） | English | 日本語（汉字优先） | 한국어 | Français | Español | Русский | 说明 |
|---|---|---|---|---|---|---|---|---|
| 地铁线路图工具包 | 地鐵路綫圖工具組 | Rail Map Toolkit | 地下鉄路線図工具一式 | 철도 노선도 툴킷 | Boîte à outils de plans ferroviaires | Kit de planos ferroviarios | Набор для схем линий | 主入口与套件总称 |
| 地铁线路图生成器 | 地鐵路綫圖產生器 | Rail Map Generator | 地下鉄路線図生成器 | 철도 노선도 생성기 | Générateur de plans ferroviaires | Generador de planos ferroviarios | Генератор схем линий | — |
| 地铁线路图绘制器 | 地鐵路綫圖繪製器 | Rail Map Painter | 地下鉄路線図画家 | 철도 노선도 그리기 | Dessinateur de plans ferroviaires | Dibujante de planos ferroviarios | Редактор схем линий | — |
| 地铁线路图放送机 | 地鐵路綫圖放送機 | Rail Map Announcer | 地下鉄路線図放送機 | 철도 노선도 안내 방송 생성기 | Annonceur ferroviaire | Anunciador ferroviario | Информатор объявлений | — |
| 地铁线路图编年器 | 地鐵路綫圖編年器 | Rail Map Chronicle | 地下鉄路線図編年器 | 철도 노선도 편년기 | Chronique de plans ferroviaires | Crónica de planos ferroviarios | Хроника схем линий | 属于 RMP 内的独立模式 |
| 地铁导视生成器 | 地鐵導視產生器 | Rail Sign Generator | 地下鉄案内表示生成器 | 철도 안내 표지 생성기 | Générateur de signalétique ferroviaire | Generador de señalética ferroviaria | Генератор транспортной навигации | — |
| 调色板 | 調色盤 | Palette | 調色板 | 팔레트 | Palette | Paleta | Палитра | — |
| 地铁线路图生成器模板 | 地鐵路綫圖產生器範本 | Rail Map Generator Templates | 地下鉄路線図生成器雛形 | 철도 노선도 생성기 템플릿 | Modèles du générateur de plans ferroviaires | Plantillas del generador de planos ferroviarios | Шаблоны генератора схем линий | 全称展开（键名仍为 `RMG Templates`） |
| 地铁线路图绘制器设计师 | 地鐵路綫圖繪製器設計師 | Rail Map Painter Designer | 地下鉄路線図画家図案家 | 철도 노선도 그리기 디자이너 | Concepteur du dessinateur de plans ferroviaires | Diseñador del dibujante de planos ferroviarios | Конструктор редактора схем линий | 全称展开（键名仍为 `RMP Designer`） |
| 地铁线路图绘制器画廊 | 地鐵路綫圖繪製器畫廊 | Rail Map Painter Gallery | 地下鉄路線図画家画廊 | 철도 노선도 그리기 갤러리 | Galerie du dessinateur de plans ferroviaires | Galería del dibujante de planos ferroviarios | Галерея редактора схем линий | 全称展开（键名仍为 `RMP Gallery`） |
| 博客 | 網誌 | Blog | 記事 | 블로그 | Blog | Blog | Блог | 不加 `RMT` 前缀（键名 `RMT Blog`） |
| 地铁线路图绘制器・出发进行 | 地鐵路綫圖繪製器・出發進行 | Rail Map Painter・Proceed Signal | 地下鉄路線図画家・出発進行 | 철도 노선도 그리기・출발 진행 | Dessinateur de plans ferroviaires・Voie libre | Dibujante de planos ferroviarios・Vía libre | Редактор схем линий・Путь свободен | 订阅全称（`RMP_CLOUD`） |
| 出发进行 | 出發進行 | Proceed Signal | 出発進行 | 출발 진행 | Voie libre | Vía libre | Путь свободен | 订阅短名（`RMP_CLOUD_SHORT_NAME`） |
| 地铁线路图绘制器・一度停车 | 地鐵路綫圖繪製器・一度停車 | Rail Map Painter・Stop and Proceed | 地下鉄路線図画家・一旦停止 | 철도 노선도 그리기・일단 정지 | Dessinateur de plans ferroviaires・Arrêt et avance | Dibujante de planos ferroviarios・Parada y avance | Редактор схем линий・Остановка и следование | 订阅全称（`RMP_EXPORT`） |
| 一度停车 | 一度停車 | Stop and Proceed | 一旦停止 | 일단 정지 | Arrêt et avance | Parada y avance | Остановка и следование | 订阅短名（`RMP_EXPORT_SHORT_NAME`） |
| 种子项目 | 種子項目 | Seed Project | 種子計画 | 시드 프로젝트 | Projet modèle | Proyecto base | Шаблонный проект | 模板仓库 |
| 爱发电 | 愛發電 | Afdian | 愛発電 | 아이파디언 | Afdian | Afdian | Afdian | 按目标语言本地化，不留简繁混字 |
| 支付宝 | 支付寶 | Alipay | 支付宝 *(或 Alipay)* | 알리페이 | Alipay | Alipay | Alipay | — |
| 微信支付 | 微信支付 | WeChat Pay | 微信支付 *(或 WeChat Pay)* | 위챗 페이 | WeChat Pay | WeChat Pay | WeChat Pay | — |
| 哔哩哔哩 | 嗶哩嗶哩 | Bilibili | Bilibili | Bilibili | Bilibili | Bilibili | Bilibili | — |
| 维基百科 | 維基百科 | Wikipedia | 百科事典 Wikipedia *(或ウィキペディア)* | 위키백과 | Wikipédia | Wikipedia | Википедия | — |
| GitHub / GitLab | GitHub / GitLab | GitHub / GitLab | GitHub / GitLab | GitHub / GitLab | GitHub / GitLab | GitHub / GitLab | GitHub / GitLab | 注意大小写，禁用 `Github` |
| PayPal / Visa / Open Collective / Zulip / Pantone® / Adobe Illustrator / Chrome / Firefox / Safari / Google Analytics | 同左 | 同左 | 同左 | 同左（Visa 卡：`Visa 카드`） | 同左 | 同左 | 同左 | 国际品牌保持官方拼写 |

---

## 三、轨道交通与线路图专业术语

| 简体中文（基准） | 繁体中文（香港） | English | 日本語（汉字优先） | 한국어 | Français | Español | Русский | 语境说明 |
|---|---|---|---|---|---|---|---|---|
| 线路 | 路綫 | Line | 路線 | 노선 | Ligne | Línea | Линия | 铁路运营线路（不用 `路线`） |
| 主线 | 主綫 | Main line | 本線 | 본선 | Ligne principale | Línea principal | Основная линия | — |
| 支线 | 支綫 | Branch | 支線 | 지선 | Branche | Ramal | Ответвление | — |
| 环线 | 環綫 | Loop line | 環状線 | 순환선 | Ligne circulaire | Línea circular | Кольцевая линия | — |
| 外部线路 | 外部路綫 | External line | 外部路線 | 외부 노선 | Ligne externe | Línea externa | Внешняя линия | — |
| 线路区间 | 路綫區間 | Line section | 路線区間 | 노선 구간 | Section de ligne | Tramo de línea | Участок линии | — |
| 线路图 / 线网图 | 路綫圖 / 綫網圖 | Route map / Network map | 路線図 / 路線網図 | 노선도 / 노선망도 | Plan de ligne / Plan du réseau | Plano de línea / Plano de red | Схема линии / Схема сети | — |
| 共线 | 共綫 | Track sharing | 線路共用 | 선로 공유 | Voies partagées | Vías compartidas | Совмещённый участок | 不用 `轨道共享` / `共線` |
| 车站 | 車站 | Station | 駅 | 역 | Station | Estación | Станция | 统一用 `车站`，不用 `站点` |
| 普通车站 | 普通車站 | Normal station | 普通駅 | 일반역 | Station normale | Estación normal | Обычная станция | — |
| 基本车站 | 基本車站 | Basic station | 基本駅 | 기본역 | Station simple | Estación básica | Базовая станция | 与换乘站对应时使用 |
| 换乘站 | 轉乘站 | Interchange station | 乗換駅 | 환승역 | Station de correspondance | Estación de transbordo | Пересадочная станция | 港繁统一用 `轉乘` |
| 终点站 | 終點站 | Terminal station | 終着駅 | 종착역 | Terminus | Estación terminal | Конечная станция | 不用 `終点駅` / `터미널` |
| 枢纽站 | 樞紐站 | Pivot station | 拠点駅 | 거점역 | Station pivot | Estación pivote | Опорная станция | 环线枢纽站 |
| 站台 | 月台 | Platform | 乗降場 | 승강장 | Quai | Andén | Платформа | 不用 `ホーム` / `플랫폼` |
| 站台门 | 月台幕門 | Platform screen door | 乗降場扉 | 승강장 안전문 | Porte palière | Puerta de andén | Платформенная дверь | — |
| 站台编号 | 月台編號 | Platform number | 乗降場番号 | 승강장 번호 | Numéro de quai | Número de andén | Номер платформы | — |
| 换乘 | 轉乘 | Interchange | 乗換 | 환승 | Correspondance | Transbordo | Пересадка | 港繁统一用 `轉乘`（不用 `轉車`/`換乘`） |
| 同站换乘 | 同站轉乘 | Within-station interchange | 駅内乗換 | 역내 환승 | Correspondance en station | Transbordo dentro de la estación | Пересадка внутри станции | — |
| 出站换乘 | 出站轉乘 | Out-of-station interchange | 駅外乗換 | 역외 환승 | Correspondance hors station | Transbordo fuera de la estación | Пересадка с выходом из станции | 闸外/出站换乘 |
| 系统外换乘 | 系統外轉乘 | Out-of-system interchange | 系統外乗換 | 시스템 외 환승 | Correspondance hors réseau | Transbordo fuera del sistema | Пересадка вне системы | — |
| 付费区换乘 | 付費區轉乘 | Paid-area interchange | 改札内乗換 | 운임 구역 내 환승 | Correspondance en zone contrôlée | Transbordo en zona de pago | Пересадка в платной зоне | 切勿译为“收费换乘/已付款” |
| 未付费区 / 付费区 | 未付費區 / 付費區 | Unpaid area / Paid area | 改札外区域 / 改札内区域 | 비운임 구역 / 운임 구역 | Zone non contrôlée / Zone contrôlée | Zona libre / Zona de pago | Бесплатная зона / Платная зона | — |
| 添加换乘 / 删除换乘 | 新增轉乘 / 刪除轉乘 | Add interchange / Delete interchange | 乗換を追加 / 乗換を削除 | 환승 추가 / 환승 삭제 | Ajouter une correspondance / Supprimer la correspondance | Añadir transbordo / Eliminar transbordo | Добавить пересадку / Удалить пересадку | — |
| 添加换乘组合 | 新增轉乘組合 | Add interchange group | 乗換群を追加 | 환승 그룹 추가 | Ajouter un groupe de correspondances | Añadir grupo de transbordos | Добавить группу пересадок | — |
| 无换乘 | 無轉乘 | No interchanges | 乗換なし | 환승 없음 | Aucune correspondance | Sin transbordos | Без пересадок | — |
| 贯通运营 | 直通運行 | Through service | 直通運転 | 직결 운행 | Service direct | Servicio directo | Сквозное движение | — |
| 非贯通运营 | 非直通運行 | Non-through service | 非直通運転 | 직결 운행 없음 | Service non direct | Servicio no directo | Без сквозного движения | — |
| 普通列车 | 普通列車 | Local train | 普通列車 | 일반 열차 | Train omnibus | Tren local | Обычный поезд | — |
| 快速列车 | 快速列車 | Express train | 快速列車 | 급행 열차 | Train express | Tren expreso | Экспресс | — |
| 直达列车 | 直達列車 | Direct train | 直通列車 | 직통 열차 | Train direct | Tren directo | Прямой поезд | — |
| 轨道交通 | 軌道交通 | Rail transit | 軌道交通 | 궤도교통 | Transport ferroviaire | Transporte ferroviario | Рельсовый транспорт | 统一不用 `鉄道交通` |
| 地铁 | 地鐵 | Metro *(伦敦特指: Tube)* | 地下鉄 | 지하철 *(地图图层通用: 도시철도)* | Métro | Metro | Метро | — |
| 有轨电车 | 有軌電車 | Tram | 路面電車 | 노면 전차 | Tramway | Tranvía | Трамвай | 统一不用 `トラム`/`트램` |
| 轻轨 | 輕軌 | Light rail | 軽軌 | 경전철 | Métro léger | Tren ligero | Лёгкое метро | — |
| 缆车 | 纜車 | Cable car | 索道 | 케이블카 | Téléphérique | Teleférico | Канатная дорога | — |
| 高速铁路 | 高速鐵路 | High-speed rail | 高速鉄道 | 고속철도 | Grande vitesse | Alta velocidad | Высокоскоростная железная дорога | — |
| 国铁 | 國鐵 | National rail | 国鉄 | 국철 | Chemin de fer national | Ferrocarril nacional | Национальная железная дорога | — |
| 市域铁路 | 市域鐵路 | Suburban railway | 市域鉄道 | 광역철도 | Train de banlieue | Ferrocarril suburbano | Пригородная железная дорога | 切勿误译为 `市営鉄道`/`기차역` |
| 城际铁路 | 城際鐵路 | Intercity railway | 都市間鉄道 | 도시간 철도 | Chemin de fer interurbain | Ferrocarril interurbano | Междугородная железная дорога | — |
| 线路标识 | 路綫標識 | Line badge | 路線記号 | 노선 표지 | Badge de ligne | Distintivo de línea | Обозначение линии | 统一取代 `标牌`/`标志`/`バッジ`/`뱃지` |
| 线路名称 / 线路编号 / 线路代码 | 路綫名稱 / 路綫編號 / 路綫代碼 | Line name / Line number / Line code | 路線名 / 路線番号 / 路線符号 | 노선 이름 / 노선 번호 / 노선 코드 | Nom de ligne / Numéro de ligne / Code de ligne | Nombre de línea / Número de línea / Código de línea | Название линии / Номер линии / Код линии | — |
| 车站名称 / 车站编号 / 车站类型 | 車站名稱 / 車站編號 / 車站類型 | Station name / Station code / Station type | 駅名 / 駅番号 / 駅種別 | 역 이름 / 역 번호 / 역 유형 | Nom de station / Code de station / Type de station | Nombre de estación / Código de estación / Tipo de estación | Название станции / Код станции / Тип станции | — |
| 中文名称 / 英文名称 | 中文名稱 / 英文名稱 | Chinese name / English name | 中国語名 / 英語名 | 중국어 이름 / 영어 이름 | Nom en chinois / Nom en anglais | Nombre en chino / Nombre en inglés | Название на китайском / Название на английском | 切勿误译为 `日本語名`/`한자 이름` |
| 中文线路名称 / 英文线路名称 | 中文路綫名稱 / 英文路綫名稱 | Chinese line name / English line name | 中国語路線名 / 英語路線名 | 중국어 노선 이름 / 영어 노선 이름 | Nom de ligne en chinois / en anglais | Nombre de línea en chino / en inglés | Название линии на китайском / на английском | — |
| 中文站名 / 英文站名 | 中文站名 / 英文站名 | Chinese station name / English station name | 中国語駅名 / 英語駅名 | 중국어 역 이름 / 영어 역 이름 | Nom de station en chinois / en anglais | Nombre de estación en chino / en inglés | Название станции на китайском / на английском | — |
| 中文次要名称 / 英文次要名称 | 中文次要名稱 / 英文次要名稱 | Secondary name in Chinese / English | 中国語副名称 / 英語副名称 | 중국어 보조 이름 / 영어 보조 이름 | Nom secondaire en chinois / en anglais | Nombre secundario en chino / en inglés | Дополнительное название на китайском / на английском | 统一取代 `第二名称`/`サブ名称`/`제2이름` |
| 运营中 / 建设中 / 暂停服务 | 營運中 / 建設中 / 暫停服務 | Operating / Under construction / Suspended | 営業中 / 建設中 / 運行休止 | 운행 중 / 공사 중 / 운행 중단 | En service / En construction / Suspendu | En servicio / En construcción / Suspendido | Действует / Строится / Приостановлено | — |
| 出口 / 出入口 | 出口 / 出入口 | Exit / Entrance | 出口 / 出入口 | 출구 / 출입구 | Sortie / Entrée | Salida / Entrada | Выход / Вход | — |
| 机场 / 铁路公司 | 機場 / 鐵路公司 | Airport / Railway company | 空港 / 鉄道会社 | 공항 / 철도 회사 | Aéroport / Compagnie ferroviaire | Aeropuerto / Compañía ferroviaria | Аэропорт / Железнодорожная компания | — |
| 走字屏 | 走馬燈 | Scrolling display | 電光掲示板 | 전광판 | Bandeau défilant | Pantalla desplazable | Бегущая строка | RMA 车厢走字屏 |
| 报站 / 广播 | 報站 / 廣播 | Announcement | 駅案内放送 | 안내 방송 | Annonce | Anuncio | Объявление | RMA 语音播报 |

---

## 四、绘图、SVG、地图与编年器术语

| 简体中文（基准） | 繁体中文（香港） | English | 日本語（汉字优先） | 한국어 | Français | Español | Русский | 语境说明 |
|---|---|---|---|---|---|---|---|---|
| 画布 | 畫布 | Canvas | 描画領域 | 캔버스 | Canevas | Lienzo | Холст | 统一取代 `画面` |
| 元素 | 元素 | Element | 要素 | 요소 | Élément | Elemento | Элемент | — |
| 节点 | 節點 | Node | 節点 | 노드 | Nœud | Nodo | Узел | — |
| 大师节点 | 大師節點 | Master node | 大師節点 | 마스터 노드 | Nœud maître | Nodo maestro | Мастер-узел | 不用 `マスター節点` |
| 杂项节点 | 雜項節點 | Miscellaneous node | その他の節点 | 기타 노드 | Nœud divers | Nodo diverso | Прочий узел | — |
| 线段 | 線段 | Line segment | 線分 | 선분 | Segment | Segmento | Сегмент | 几何对象，繁中用 `線` 不用 `綫` |
| 直线 | 直線 | Straight line | 直線 | 직선 | Ligne droite | Línea recta | Прямая | — |
| 平行线段 | 平行線段 | Parallel line | 平行線分 | 평행 선분 | Segment parallèle | Segmento paralelo | Параллельный сегмент | 不用 `並列路線`/`平行路線` |
| 合并线段 | 合併線段 | Reconciled line | 統合線分 | 통합 선분 | Segment fusionné | Segmento combinado | Объединённый сегмент | 繁中注意用 `合併` 非 `合並` |
| 路径 / 矢量路径 | 路徑 / 向量路徑 | Path / Vector path | 経路 / 描画経路 | 경로 / 벡터 경로 | Chemin / Chemin vectoriel | Ruta / Ruta vectorial | Путь / Векторный путь | 不用 `パス`/`道`/`길` |
| 线段路径 | 線段路徑 | Line path | 線分経路 | 선분 경로 | Chemin de segment | Ruta de segmento | Путь сегмента | — |
| 平滑路径 / 平滑度 | 平滑路徑 / 平滑度 | Smooth path / Smoothing | 平滑経路 / 平滑度 | 매끄러운 경로 / 평활도 | Chemin lissé / Lissage | Ruta suave / Suavizado | Сглаженный путь / Сглаживание | — |
| 自由绘制线段 | 自由繪製線段 | Freeform path | 自由描画経路 | 자유 그리기 경로 | Tracé libre | Ruta libre | Произвольный путь | — |
| 控制点 / 宽度控制点 | 控制點 / 闊度控制點 | Control point / Width stops | 制御点 / 幅の制御点 | 제어점 / 너비 제어점 | Point de contrôle / Points de largeur | Punto de control / Puntos de ancho | Контрольная точка / Точки ширины | 不用 `コントロールポイント` |
| 起点 / 终点 | 起點 / 終點 | Start point / End point | 始点 / 終点 | 시작점 / 끝점 | Point de départ / Point d'arrivée | Punto inicial / Punto final | Начальная точка / Конечная точка | 统一取代 `起始点`/`结束点`/`開始点`/`종말점` |
| 线端形状 | 線端形狀 | Line cap | 線端形状 | 선 끝 모양 | Extrémité de segment | Extremo de segmento | Форма концов | 不用 `キャップ` |
| 起点形状 / 终点形状 | 起點形狀 / 終點形狀 | Start cap / End cap | 始点形状 / 終点形状 | 시작점 모양 / 끝점 모양 | Extrémité initiale / Extrémité finale | Extremo inicial / Extremo final | Начальный конец / Конечный конец | — |
| 平头 / 圆头 / 方头 | 平頭 / 圓頭 / 方頭 | Flat cap / Round cap / Square cap | 平形 / 丸形 / 角形 | 평평한 모양 / 둥근 모양 / 사각 모양 | Plat / Arrondi / Carré | Plano / Redondeado / Cuadrado | Плоский / Закруглённый / Квадратный | — |
| 转角形状 | 轉角形狀 | Line join | 接合部形状 | 선 연결 모양 | Jonction de segment | Unión de segmento | Форма стыка | — |
| 风格（系统/城市/视觉风格） | 風格 | Style | 様式 | 스타일 | Style | Estilo | Стиль | 用于 RMG 整体风格、报站风格、城市视觉风格等 |
| 样式 / 线段样式 | 樣式 / 線段樣式 | Style / Line style | 様式 / 線分様式 | 스타일 / 선분 스타일 | Style / Style de segment | Estilo / Estilo de segmento | Стиль / Стиль сегмента | 用于 RMP 线段/元素/图层样式、RMG 面板内具体年份及盖板样式、RSG/RMP Designer 样式；不用 `デザイン`/`모양`/`모습` |
| 填充 | 填滿 | Fill | 塗り | 채우기 | Remplissage | Relleno | Заливка | — |
| 描边 / 描边宽度 | 描邊 / 描邊闊度 | Stroke / Stroke width | 輪郭線 / 輪郭線の幅 | 윤곽선 / 윤곽선 너비 | Contour / Épaisseur du contour | Trazo / Grosor del trazo | Обводка / Ширина обводки | 区分一般 `边框`(Border) |
| 颜色 / 背景色 / 前景色 | 顏色 / 背景色 / 前景色 | Colour / Background colour / Foreground colour | 色 / 背景色 / 前景色 | 색상 / 배경색 / 전경색 | Couleur / Couleur d'arrière-plan / Couleur de premier plan | Color / Color de fondo / Color de primer plano | Цвет / Цвет фона / Цвет переднего плана | — |
| 主色 | 主色 | Main colour | 主色 | 주 색상 | Couleur principale | Color principal | Основной цвет | 区分 `默认颜色`(기본 색상) |
| 黑 / 白 | 黑 / 白 | Black / White | 黒 / 白 | 검정 / 흰색 | Noir / Blanc | Negro / Blanco | Чёрный / Белый | 替代 `rmg-translate` 外来词 `블랙`/`화이트` |
| 透明背景 | 透明背景 | Transparent background | 透明背景 | 투명 배경 | Arrière-plan transparent | Fondo transparente | Прозрачный фон | — |
| 不透明度 | 不透明度 | Opacity | 不透明度 | 불투명도 | Opacité | Opacidad | Непрозрачность | 数值 100% 为不透明，勿写 `透明度` |
| 字体 / 字号 / 字重 | 字體 / 字號 / 字重 | Font family / Font size / Font weight | 書体 / 文字寸法 / 文字の太さ | 글꼴 / 글자 크기 / 글자 굵기 | Police / Taille de police / Graisse | Fuente / Tamaño de fuente / Grosor | Шрифт / Размер шрифта / Насыщенность | — |
| 斜体 | 斜體 | Italic | 斜体 | 기울임꼴 | Italique | Cursiva | Курсив | 不用 `イタリック体` |
| 文字 / 单行文字 / 多行文字 | 文字 / 單行文字 / 多行文字 | Text / Single-line text / Multi-line text | 文字 / 単行文字 / 複数行文字 | 텍스트 / 한 줄 텍스트 / 여러 줄 텍스트 | Texte / Texte sur une ligne / Texte multiligne | Texto / Texto en una línea / Texto multilínea | Текст / Однострочный текст / Многострочный текст | 统一取代 `文本`/`テキスト` |
| 文字对齐 / 左对齐 / 居中对齐 / 右对齐 | 文字對齊 / 靠左對齊 / 置中對齊 / 靠右對齊 | Text alignment / Align left / Align centre / Align right | 文字揃え / 左揃え / 中央揃え / 右揃え | 텍스트 정렬 / 왼쪽 정렬 / 가운데 정렬 / 오른쪽 정렬 | Alignement du texte / Aligner à gauche / Centrer / Aligner à droite | Alineación de texto / Alinear a la izquierda / Centrar / Alinear a la derecha | Выравнивание текста / По левому краю / По центру / По правому краю | — |
| 文字锚点 / 文字起始端 / 文字末尾端 | 文字錨點 / 文字起始端 / 文字末尾端 | Text anchor / Text start / Text end | 文字基準点 / 文字始端 / 文字終端 | 텍스트 기준점 / 텍스트 시작점 / 텍스트 끝점 | Ancrage du texte / Début du texte / Fin du texte | Anclaje de texto / Inicio del texto / Fin del texto | Привязка текста / Начало текста / Конец текста | — |
| 显性基线 | 顯性基線 | Dominant baseline | 基準線 | 기준선 | Ligne de base dominante | Línea base dominante | Доминирующая базовая линия | 几何基线用 `線`；修正 `ko` `바셀린` 误译 |
| 竖排名称 | 直排名稱 | Vertical names | 名称縦書き | 이름 세로쓰기 | Noms verticaux | Nombres verticales | Вертикальные названия | — |
| 图层 / 线层 | 圖層 / 線層 | Layer / Line layer | 階層 / 線層 | 레이어 / 선 레이어 | Calque / Calque de segment | Capa / Capa de segmento | Слой / Слой сегмента | — |
| 深度 | 深度 | Depth | 深度 | 깊이 | Profondeur | Profundidad | Глубина | SVG zIndex |
| 布局 | 佈局 | Layout | 配置 | 배치 | Disposition | Disposición | Макет | 不用 `レイアウト` |
| 宽度 / 高度 / 大小 | 闊度 / 高度 / 大小 | Width / Height / Size | 幅 / 高さ / 寸法 | 너비 / 높이 / 크기 | Largeur / Hauteur / Taille | Ancho / Alto / Tamaño | Ширина / Высота / Размер | 物理尺寸用 `寸法`，文件大小用 `容量` |
| 位置 / 中心 / 中间 | 位置 / 中心 / 中間 | Position / Centre / Middle | 位置 / 中心 / 中央 | 위치 / 중심 / 가운데 | Position / Centre / Milieu | Posición / Centro / Medio | Позиция / Центр / Середина | — |
| 顶部 / 底部 / 左侧 / 右侧 | 頂部 / 底部 / 左側 / 右側 | Top / Bottom / Left / Right | 上端 / 下端 / 左 / 右 | 맨 위 / 맨 아래 / 왼쪽 / 오른쪽 | Haut / Bas / Gauche / Droite | Arriba / Abajo / Izquierda / Derecha | Сверху / Снизу / Слева / Справа | — |
| 横向 / 纵向 | 橫向 / 縱向 | Horizontal / Vertical | 横方向 / 縦方向 | 가로 / 세로 | Horizontal / Vertical | Horizontal / Vertical | Горизонтально / Вертикально | — |
| 偏移 / 名称偏移 | 偏移 / 名稱偏移 | Offset / Name offset | 位置補正 / 名称位置補正 | 오프셋 / 이름 위치 보정 | Décalage / Décalage du nom | Desplazamiento / Desplazamiento del nombre | Смещение / Смещение названия | 统一取代 `オフセット` |
| 平移（坐标） | 平移（坐標） | Translate | 平行移動 | 평행 이동 | Translater | Trasladar | Сместить | 修正 `转化`/`轉化`/`変換` 误译 |
| 缩放比例 / 显示倍率 | 縮放比例 / 顯示倍率 | Scale / Zoom | 拡縮率 / 表示倍率 | 크기 비율 / 배율 | Échelle / Zoom | Escala / Zoom | Масштаб / Увеличение | 不用 `スケール`/`スケーリング` |
| 放大 / 缩小 | 放大 / 縮小 | Zoom in / Zoom out | 拡大 / 縮小 | 확대 / 축소 | Zoom avant / Zoom arrière | Acercar / Alejar | Увеличить / Уменьшить | — |
| 旋转角度 / 图标旋转角度 | 旋轉角度 / 圖示旋轉角度 | Rotation / Icon rotation | 回転角度 / 図標回転角度 | 회전 각도 / 아이콘 회전 각도 | Rotation / Rotation de l'icône | Rotación / Rotación del icono | Поворот / Поворот значка | — |
| 磁性吸附 / 参考线 | 磁性吸附 / 參考線 | Magnetic snap / Guidelines | 磁気吸着 / 基準線 | 자석 정렬 / 안내선 | Aimantation / Repères | Ajuste magnético / Guías | Привязка / Направляющие | — |
| 独特属性 | 獨特屬性 | Specific attributes | 独自属性 | 고유 속성 | Attributs spécifiques | Atributos específicos | Уникальные атрибуты | 统一取代 `特定の属性` 及韩语 5 种变体 |
| 属性 / 值 / 空值 / 变量 | 屬性 / 值 / 空值 / 變數 | Attributes / Value / Empty / Variable | 属性 / 値 / 空値 / 変数 | 속성 / 값 / 빈 값 / 변수 | Attributs / Valeur / Vide / Variable | Atributos / Valor / Vacío / Variable | Атрибуты / Значение / Пусто / Переменная | `rmp-designer:insertVariable` 统一用 `变量` |
| 组件 | 元件 | Components | 部品 | 구성 요소 | Composants | Componentes | Компоненты | `rmp-designer` 统一取代 `組件`/`コンポーネント` |
| 模板 | 範本 | Template | 雛形 | 템플릿 | Modèle | Plantilla | Шаблон | 修正简中 `模本`/`模版`、韩语 `틀` |
| 图标 | 圖示 | Icon | 図標 | 아이콘 | Icône | Icono | Значок | 统一取代 `図標`/`アイコン`/`ロゴ` |
| 滤镜 / 遮罩 | 濾鏡 / 遮罩 | Filter / Mask | フィルター / 遮蔽 | 필터 / 마스크 | Filtre / Masque | Filtro / Máscara | Фильтр / Маска | SVG 滤镜保留 `フィルター` |
| 块 | 塊 | Block | 要素塊 | 블록 | Bloc | Bloque | Блок | SVG 属性/条件块 |
| 时间线 / 轨道 | 時間線 / 軌道 | Timeline / Track | 時間軸 / 軌道 | 타임라인 / 트랙 | Chronologie / Piste | Línea de tiempo / Pista | Шкала времени / Дорожка | 编年器编辑轨道 |
| 帧 / 关键帧 / 帧率 | 幀 / 關鍵幀 / 幀率 | Frame / Keyframe / Frame rate | 駒 / 基準駒 / 毎秒駒数 | 프레임 / 키프레임 / 프레임 속도 | Image / Image clé / Fréquence d'images | Fotograma / Fotograma clave / Velocidad de fotogramas | Кадр / Ключевой кадр / Частота кадров | 统一取代 `影格`/`フレーム` |
| 退场 | 退場 | Exit animation | 退場 | 퇴장 | Animation de sortie | Animación de salida | Анимация выхода | 统一取代 `退出`/`離開` |
| 标注 / 标签 | 標註 / 標籤 | Annotation / Label | 注記 / 標記 | 주석 / 레이블 | Annotation / Étiquette | Anotación / Etiqueta | Аннотация / Метка | 区分画面标注与属性标签 |
| 图片 / 视频 / 音频 | 圖片 / 影片 / 音訊 | Image / Video / Audio | 画像 / 動画 / 音声 | 이미지 / 동영상 / 오디오 | Image / Vidéo / Audio | Imagen / Vídeo / Audio | Изображение / Видео / Аудио | 通常用 `圖片`/`图片`；相机拍摄照片仅在对应场景用 `相片`/`照片` |
| 主干路 / 次干路 / 支路 / 步道 / 水域 | 主幹路 / 次幹路 / 支路 / 步道 / 水域 | Arterial road / Collector road / Local road / Walking path / Water | 幹線道路 / 補助幹線道路 / 生活道路 / 歩道 / 水域 | 간선도로 / 보조간선도로 / 생활도로 / 보행로 / 수역 | Artère / Voie collectrice / Rue locale / Sentier piéton / Eau | Vía arterial / Vía colectora / Calle local / Sendero peatonal / Agua | Магистральная улица / Второстепенная дорога / Местная дорога / Пешеходная дорожка / Водоём | 地理底图分类 |

---

## 五、通用 UI 操作与系统术语

| 简体中文（基准） | 繁体中文（香港） | English | 日本語（汉字优先） | 한국어 | Français | Español | Русский | 语境说明 |
|---|---|---|---|---|---|---|---|---|
| 项目 *(工程)* | 項目 | Project | 計画 | 프로젝트 | Projet | Proyecto | Проект | 区分列表“条目” |
| 条目 *(列表项)* | 項目 *(或條目)* | Item | 項目 | 항목 | Élément | Elemento | Элемент | 切勿误译为 `プロジェクト`/`프로젝트` |
| 作品 | 作品 | Work | 作品 | 작품 | Œuvre | Obra | Работа | 画廊与用户创作物 |
| 配置文件 | 設定檔 | Configuration file | 設定文書 | 설정 파일 | Fichier de configuration | Archivo de configuración | Файл конфигурации | — |
| 本地文件 | 本機檔案 | Local file | 端末内文書 | 로컬 파일 | Fichier local | Archivo local | Локальный файл | 禁用非日语 `ローカル`/`本地` 混写 |
| 本地存档 / 云端存档 | 本地存檔 / 雲端存檔 | Local save / Cloud save | 端末内保存資料 / 遠隔保存資料 | 로컬 저장 파일 / 클라우드 저장 파일 | Sauvegarde locale / Sauvegarde cloud | Guardado local / Guardado en la nube | Локальное сохранение / Облачное сохранение | 禁用 `本地保存`/`雲保存` |
| 新建 / 新建项目 | 新增 / 新增項目 | New / New project | 新規 / 新規計画 | 새로 만들기 / 새 프로젝트 | Nouveau / Nouveau projet | Nuevo / Nuevo proyecto | Создать / Новый проект | — |
| 添加 | 新增 | Add | 追加 | 추가 | Ajouter | Añadir | Добавить | 繁中不用 `添加`；韩语禁用 `첨가` |
| 打开 / 关闭 | 開啟 / 關閉 | Open / Close | 開く / 閉じる | 열기 / 닫기 | Ouvrir / Fermer | Abrir / Cerrar | Открыть / Закрыть | 繁中不用 `打開` |
| 保存 | 儲存 | Save | 保存 | 저장 | Enregistrer | Guardar | Сохранить | 简中不用 `储存`；繁中不用 `保存` |
| 导入 / 导出 | 匯入 / 匯出 | Import / Export | 読込 / 書出 *(动词: 読み込む / 書き出す)* | 가져오기 / 내보내기 | Importer / Exporter | Importar / Exportar | Импорт / Экспорт | 韩语统一用 `가져오기`（不用 `불러오기`） |
| 上传 / 下载 | 上載 / 下載 | Upload / Download | 送信 / 取得 | 업로드 / 다운로드 | Téléverser / Télécharger | Subir / Descargar | Загрузить / Скачать | 繁中统一用 `上載`（不用 `上傳`） |
| 提交 / 提交作品 | 提交 / 提交作品 | Submit / Submit work | 提出 / 作品を提出 | 제출 / 작품 제출 | Soumettre / Soumettre une œuvre | Enviar / Enviar obra | Отправить / Отправить работу | 与上传（`送信`）区分 |
| 复制 / 创建副本 | 複製 / 製作副本 | Copy / Duplicate | 複写 / 複製 | 복사 / 복제 | Copier / Dupliquer | Copiar / Duplicar | Копировать / Дублировать | 剪贴板复制用 `複写`，复制对象用 `複製` |
| 剪切 / 粘贴 | 剪下 / 貼上 | Cut / Paste | 切取 / 貼付 *(动词: 切り取り / 貼り付け)* | 잘라내기 / 붙여넣기 | Couper / Coller | Cortar / Pegar | Вырезать / Вставить | 繁中不用 `粘貼` |
| 删除 / 移除 | 刪除 / 移除 | Delete / Remove | 削除 / 除去 | 삭제 / 제거 | Supprimer / Retirer | Eliminar / Quitar | Удалить / Убрать | 区分永久删除与从列表移除 |
| 清空 | 清空 | Clear | 消去 | 비우기 | Effacer | Borrar | Очистить | 不用 `クリア` |
| 撤销 / 重做 | 復原 / 重做 | Undo / Redo | 元に戻す / やり直す | 실행 취소 / 다시 실행 | Annuler / Rétablir | Deshacer / Rehacer | Отменить / Повторить | 繁中不用 `撤銷` |
| 重置 | 重設 | Reset | 初期化 *(密码: 再設定)* | 초기화 *(密码: 재설정)* | Réinitialiser | Restablecer | Сбросить | 密码重置不用 `初期化` |
| 确认 / 取消 / 完成 | 確定 / 取消 / 完成 | Confirm / Cancel / Done | 確認 / 取消 / 完了 | 확인 / 취소 / 완료 | Confirmer / Annuler / Terminé | Confirmar / Cancelar / Listo | Подтвердить / Отмена / Готово | `ja` 不用 `キャンセル` |
| 是 / 否 / 好 | 是 / 否 / 好 | Yes / No / OK | はい / いいえ / 了解 | 예 / 아니요 / 확인 | Oui / Non / OK | Sí / No / Aceptar | Да / Нет / ОК | — |
| 应用 / 更改 / 编辑 / 更新 | 套用 / 更改 / 編輯 / 更新 | Apply / Change / Edit / Update | 適用 / 変更 / 編集 / 更新 | 적용 / 변경 / 편집 / 업데이트 | Appliquer / Changer / Modifier / Mettre à jour | Aplicar / Cambiar / Editar / Actualizar | Применить / Изменить / Редактировать / Обновить | 繁中不用 `應用` |
| 选择 / 多选 / 全选 | 選擇 / 多選 / 全選 | Select / Multiple selection / Select all | 選択 / 複数選択 / 全選択 | 선택 / 다중 선택 / 모두 선택 | Sélectionner / Sélection multiple / Tout sélectionner | Seleccionar / Selección múltiple / Seleccionar todo | Выбрать / Множественный выбор / Выбрать всё | — |
| 选择器 | 選擇器 *(色板: 拾取器)* | Selector *(色板: Picker)* | 選択器 | 선택기 | Sélecteur | Selector | Селектор *(色板: Палитра)* | 替代 `ピッカー`/`セレクター` |
| 按钮 | 按鈕 | Button | ボタン | 버튼 | Bouton | Botón | Кнопка | 保留 `ボタン`（不用生僻字 `釦`） |
| 移动 / 向上 / 向下 / 向左 / 向右 | 移動 / 向上 / 向下 / 向左 / 向右 | Move / Up / Down / Left / Right | 移動 / 上へ / 下へ / 左へ / 右へ | 이동 / 위로 / 아래로 / 왼쪽으로 / 오른쪽으로 | Déplacer / Haut / Bas / Gauche / Droite | Mover / Arriba / Abajo / Izquierda / Derecha | Переместить / Вверх / Вниз / Влево / Вправо | — |
| 拖动 | 拖曳 | Drag | 引き移動 | 끌기 *(或 드래그)* | Faire glisser | Arrastrar | Перетащить | 简中统一取代 `拖拽`；日语禁用 `引きずる` |
| 点击 / 双击 | 點擊 / 按兩下 | Click / Double-click | 押下 / 二度押し | 클릭 / 더블클릭 | Cliquer / Double-cliquer | Hacer clic / Doble clic | Нажать / Двойной щелчок | 句中可按自然动宾写作 `〜を押す` |
| 快捷键 / 剪贴板 | 快速鍵 / 剪貼簿 | Shortcuts / Clipboard | 短縮操作 / 一時保管領域 | 단축키 / 클립보드 | Raccourcis / Presse-papiers | Atajos / Portapapeles | Горячие клавиши / Буфер обмена | — |
| 切换 / 收起 / 展开 | 切換 / 收合 / 展開 | Switch / Collapse / Expand | 切替 / 折り畳む / 展開 | 전환 / 접기 / 펼치기 | Basculer / Réduire / Développer | Cambiar / Contraer / Expandir | Переключить / Свернуть / Развернуть | `ja` 不用假名 `折りたたむ` |
| 显示 / 隐藏 / 不再显示 | 顯示 / 隱藏 / 不再顯示 | Show / Hide / Don't show again | 表示 / 非表示 / 次回から表示しない | 표시 / 숨기기 / 다시 표시하지 않음 | Afficher / Masquer / Ne plus afficher | Mostrar / Ocultar / No volver a mostrar | Показать / Скрыть / Больше не показывать | — |
| 预览 | 預覽 | Preview | 事前確認 *(音频: 試聴)* | 미리 보기 | Aperçu | Vista previa | Предпросмотр | 韩语统一空格 `미리 보기` |
| 重新加载 | 重新載入 | Reload | 再読込 | 다시 불러오기 | Recharger | Recargar | Перезагрузить | 替代 `リロード` |
| 返回 / 返回列表 / 上一步 / 下一步 / 继续 | 返回 / 返回列表 / 上一步 / 下一步 / 繼續 | Back / Back to list / Previous / Next / Continue | 戻る / 一覧に戻る / 前へ / 次へ / 続行 | 돌아가기 / 목록으로 돌아가기 / 이전 / 다음 / 계속 | Retour / Retour à la liste / Précédent / Suivant / Continuer | Atrás / Volver a la lista / Anterior / Siguiente / Continuar | Назад / Назад к списку / Предыдущий / Далее / Продолжить | — |
| 菜单 / 选项 / 设置 / 更多设置 | 選單 / 選項 / 設定 / 更多設定 | Menu / Options / Settings / More settings | 操作一覧 / 選択肢 / 設定 / 詳細設定 | 메뉴 / 옵션 / 설정 / 추가 설정 | Menu / Options / Paramètres / Plus de paramètres | Menú / Opciones / Configuración / Más configuración | Меню / Параметры / Настройки / Дополнительные настройки | — |
| 默认 / 默认值 / 自定义 | 預設 / 預設值 / 自訂 | Default / Default value / Custom | 既定 / 既定値 / 独自設定 | 기본 / 기본값 / 사용자 지정 | Par défaut / Valeur par défaut / Personnalisé | Predeterminado / Valor predeterminado / Personalizado | По умолчанию / Значение по умолчанию / Пользовательский | `ja` 不用 `デフォルト`/`カスタム` |
| 当前 / 自动 / 标准 / 基本 / 附加 | 目前 / 自動 / 標準 / 基本 / 附加 | Current / Auto / Standard / Basic / Additional | 現在 / 自動 / 標準 / 基本 / 追加 | 현재 / 자동 / 표준 / 기본 / 추가 | Actuel / Auto / Standard / Basique / Supplémentaire | Actual / Automático / Estándar / Básico / Adicional | Текущий / Авто / Стандартный / Базовый / Дополнительный | 繁中统一用 `目前`（不用 `當前`） |
| 浅色 / 深色 / 跟随系统 | 淺色 / 深色 / 跟隨系統 | Light / Dark / Follow system | 明色 / 暗色 / 端末設定に従う | 밝은 색 / 어두운 색 *(主题: 밝은/어두운 테마)* / 시스템 설정 따름 | Clair / Sombre / Suivre le système | Claro / Oscuro / Seguir al sistema | Светлая / Тёмная / Как в системе | — |
| 账户 / 登录 / 登出 / 密码 / 邮箱地址 | 帳戶 / 登入 / 登出 / 密碼 / 電郵地址 | Account / Log in / Log out / Password / Email | 利用登録 / ログイン / ログアウト / 暗証語 / 電子メール | 계정 / 로그인 / 로그아웃 / 비밀번호 / 이메일 | Compte / Se connecter / Se déconnecter / Mot de passe / Adresse e-mail | Cuenta / Iniciar sesión / Cerrar sesión / Contraseña / Correo electrónico | Учётная запись / Войти / Выйти / Пароль / Эл. почта | `ja` 保留 `ログイン`/`ログアウト`；简中不用 `账号` |
| 订阅 | 訂閱 | Subscription | 定期契約 *(简称: 契約)* | 구독 | Abonnement | Suscripción | Подписка | `ja` 统一取代 `サブスクリプション`/`購読` |
| 兑换 / 兑换码 | 兌換 / 兌換碼 | Redeem / Redemption code | 引換 / 引換符号 | 교환 / 교환 코드 | Utiliser / Code d'échange | Canjear / Código de canje | Активировать / Код активации | 统一取代 `CDKey`/`CD키` |
| 积分 | 積分 | Points | 点数 | 포인트 | Points | Puntos | Баллы | 统一取代 `点数`/`크레딧` |
| 捐赠 | 捐款 *(动词: 捐贈)* | Donation | 寄付 | 기부 | Don | Donación | Пожертвование | — |
| 审核 / 社区审核 | 審核 / 社群審核 | Review / Community review | 審査 / 公開審査 | 검토 / 커뮤니티 검토 | Revue / Revue communautaire | Revisión / Revisión comunitaria | Проверка / Проверка сообществом | `ja` 不用 `レビュー`/`共同審査` |
| 社区 / 贡献者 / 核心贡献者 / 作者 / 管理员 | 社群 / 貢獻者 / 核心貢獻者 / 作者 / 管理員 | Community / Contributors / Core contributors / Authors / Administrator | 交流圏 / 貢献者 / 主要貢献者 / 作者 / 管理者 | 커뮤니티 / 기여자 / 핵심 기여자 / 작성자 / 관리자 | Communauté / Contributeurs / Contributeurs principaux / Auteurs / Administrateur | Comunidad / Colaboradores / Colaboradores principales / Autores / Administrador | Сообщество / Участники / Основные участники / Авторы / Администратор | `ja` 不用 `コントリビューター`/`著者` |
| GitHub 议题 | GitHub 議題 | GitHub issue | GitHub 課題 | GitHub 이슈 | Ticket GitHub | Incidencia de GitHub | Задача GitHub | 八语统一本地化，不用 `問題`/`문제`/`イシュー` |
| 条款及细则 | 條款及細則 | Terms and conditions | 利用規約 | 이용 약관 | Conditions générales | Términos y condiciones | Условия использования | 统一取代 `条款和条件`/`条款与细则`/`조관 및 세칙` |
| 关于 / 帮助 / 帮助与支持 / 教程 / 联系我们 | 關於 / 說明 / 說明與支援 / 教學 / 聯絡我們 | About / Help / Help and support / Tutorial / Contact us | 概要 / 操作案内 / 操作案内と支援 / 操作手引き / お問い合わせ | 정보 / 도움말 / 도움말 및 지원 / 사용 안내 / 문의하기 | À propos / Aide / Aide et assistance / Tutoriel / Nous contacter | Acerca de / Ayuda / Ayuda y soporte / Tutorial / Contáctanos | О приложении / Справка / Помощь и поддержка / Руководство / Связаться с нами | — |
| 基本信息 / 详情 / 描述 / 备注 / 状态 / 类别·类型 | 基本資訊 / 詳情 / 描述 / 備註 / 狀態 / 類型 | Basic information / Details / Description / Notes / Status / Type | 基本情報 / 詳細 / 説明 / 備考 / 状態 / 種類 | 기본 정보 / 세부 정보 / 설명 / 메모 / 상태 / 유형 | Informations de base / Détails / Description / Notes / Statut / Type | Información básica / Detalles / Descripción / Notas / Estado / Tipo | Основная информация / Подробности / Описание / Примечания / Статус / Тип | 简中不用 `资讯`；繁中不用 `信息` |
| 数据 / 链接 / 标识符 / 格式 / 版本 / 单位 | 資料 / 連結 / 識別碼 / 格式 / 版本 / 單位 | Data / Link / ID / Format / Version / Unit | 資料 / 接続先 / 識別子 / 形式 / 版 / 単位 | 데이터 / 링크 / 식별자 / 형식 / 버전 / 단위 | Données / Lien / Identifiant / Format / Version / Unité | Datos / Enlace / ID / Formato / Versión / Unidad | Данные / Ссылка / Идентификатор / Формат / Версия / Единица | 繁中不用 `數據`/`鏈接` |
| 错误 / 错误代码 / 错误信息 / 警告 | 錯誤 / 錯誤代碼 / 錯誤訊息 / 警告 | Error / Error code / Error message / Warning | 異常・誤り / 異常番号 / 異常内容 / 警告 | 오류 / 오류 코드 / 오류 메시지 / 경고 | Erreur / Code d'erreur / Message d'erreur / Avertissement | Error / Código de error / Mensaje de error / Advertencia | Ошибка / Код ошибки / Сообщение об ошибке / Предупреждение | `ja` 系统/运行时用 `異常`，输入校验用 `誤り` |
| 文件无效。 / 文件类型无效。 | 檔案無效。 / 檔案類型無效。 | Invalid file! / Invalid file type! | 無効な文書です。 / 無効な文書形式です。 | 잘못된 파일입니다. / 잘못된 파일 형식입니다. | Fichier invalide ! / Type de fichier invalide ! | ¡Archivo no válido! / ¡Tipo de archivo no válido! | Недопустимый файл! / Недопустимый тип файла! | — |
| 国家/地区 / 城市 / 翻译 / 多语言 / 遥测 | 國家/地區 / 城市 / 翻譯 / 多語言 / 遙測 | Country/Region / City / Translate / Multi-languages / Telemetry | 国・地域 / 都市 / 翻訳 / 多言語 / 遠隔測定 | 국가/지역 / 도시 / 번역 / 다중 언어 / 원격 측정 | Pays/Région / Ville / Traduire / Multilingue / Télémétrie | País/Región / Ciudad / Traducir / Multilingüe / Telemetría | Страна/Регион / Город / Перевод / Многоязычность / Телеметрия | — |
| 项目仓库 / 网站 / Cookies / 浏览器 / 设备 / 应用程序 | 項目儲存庫 / 網站 / Cookies / 瀏覽器 / 裝置 / 應用程式 | Project repository / Website / Cookies / Browser / Device / Apps | 計画保管庫 / サイト / クッキー / 閲覧器 / 端末 / 応用工具 | 프로젝트 저장소 / 웹사이트 / 쿠키 / 브라우저 / 기기 / 앱 | Dépôt du projet / Site web / Cookies / Navigateur / Appareil / Applications | Repositorio del proyecto / Sitio web / Cookies / Navegador / Dispositivo / Aplicaciones | Репозиторий проекта / Веб-сайт / Cookies / Браузер / Устройство / Приложения | `ja` 网站用 `サイト`（严禁 `網頁`），Cookies 统一 `クッキー` |
| 开关 / 四舍五入 | 開關 / 四捨五入 | Boolean switch / Round number | 切替器 / 四捨五入 | 스위치 / 반올림 | Interrupteur / Arrondir | Interruptor / Redondear | Переключатель / Округлить | — |

---

## 六、常见误译避坑清单（校对速查）

| 常见坑 | 错误写法（禁用） | 正确写法 |
|---|---|---|
| 日语把“中文”错译成“日语” | `日本語名`、`日本語備考`、`日本語サブ名称` | `中国語名`、`中国語備考`、`中国語副名称` |
| 韩语把“中文”错译成“汉字” | `한자 이름`、`한자 설명`、`한자 제2이름` | `중국어 이름`、`중국어 메모`、`중국어 보조 이름` |
| 日语中文式造词 | `網頁`、`雲保存`、`本地保存`、`檔案`、`系統書体`、`随意的` | `サイト`、`遠隔保存資料`、`端末内保存資料`、`文書`、`端末標準書体`、`任意` |
| `line` / `path` 误作文本行或道路 | `ja`: `行` / `道` / `回線`；`ko`: `줄` / `길` | `ja`: `路線` / `線分` / `経路`；`ko`: `노선` / `선분` / `경로` |
| `item` 误作工程 `project` | `ja`: `プロジェクト`；`ko`: `프로젝트`（指单条记录时） | `ja`: `項目`；`ko`: `항목` |
| `work` 误作动词“工作” | `ko`: `일하다`、`일하다물`；`ja`/`ko`: `作業`/`작업` | `ko`: `작품`；`ja`: `作品` |
| `station` 误作“电视台” | `ko`: `방송국 검색` | `ko`: `역 검색` |
| `baseline` 误作“凡士林” | `ko`: `현성 바셀린` | `ko`: `기준선` |
| `Right`（向右）误作“正确” | `ko`: `맞아요 (더)` | `ko`: `오른쪽 (크게)` |
| `Translate`（平移）误作“转化” | `zh-Hans`: `转化`；`zh-Hant`: `轉化`；`ja`: `変換` | `zh-Hans`: `平移`；`zh-Hant`: `平移`；`ja`: `平行移動` |
| `Paid area` 误作“已付款” | `ko`: `결제완료 구역`、`유료환승` | `ko`: `운임 구역`、`운임 구역 내 환승` |
| `停靠` 误作航天器“对接” | `ja`: `ドッキング` | `ja`: `停車駅` |
| `dragging` 误作“拖拽拖累” | `ja`: `引きずる` | `ja`: `引き移動` |
| 简体字混入繁中 / 繁体字混入简中 | `zh-Hant`: `无法`/`个`/`从`/`时`/`参`/`宽`/`较`/`将`/`虽`/`这`；`zh-Hans`: `丟`/`刪`/`們`/`部份`/`模本`/`模版` | 严格区分字形，改前跑脚本扫描 |
