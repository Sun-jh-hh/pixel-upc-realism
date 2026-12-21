# 唐岛湾校区离线模型

`campus-data.js` 供游戏切换至 3D 场景时加载。脚本将完整的 GLB 以 Base64 放入 `window.PixelCampusGLB`，浏览器可从解压后的本地目录打开游戏。模型的几何、材质、贴图、节点名称、坐标及原始署名全部保留。使用现成文件游玩无需安装 Node.js。

## 重新打包

开发者将原始模型置于项目的 `outputs/唐岛湾校区.glb` 后，使用 Node.js 在项目根目录执行下列命令。

```powershell
node tools/pack-campus.cjs
```

脚本仅使用 Node.js 内置模块，覆盖生成的 `assets3d/campus-data.js` 后回读解码，逐字节核对模型。当前模型有 34,826,012 字节，SHA-256 为 `0f1d8ab8ecb92438ef59932439d158bb819515a2725fd5b9083a4a19553019ca`。

## 离线渲染引擎

`engine.js` 内嵌 Three.js 0.170.0 和 GLTFLoader，许可见 [THREE-LICENSE.txt](THREE-LICENSE.txt)。需要重建引擎时，在独立开发目录中安装 `three@0.170.0` 与 `esbuild@0.25.12`，将以下内容保存为 `entry.js`。

```js
import * as THREE from "three";
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
window.PixelEngine = { THREE, GLTFLoader };
```

运行 `npx esbuild entry.js --bundle --minify --target=es2020 --format=iife --legal-comments=inline --outfile=engine.js`。将输出文件和 Three.js 的许可证放回本目录。游戏运行时从本地加载引擎。

## 天空与景观纹理

`landscape-data.js` 以 WebP 数据保存唐岛湾校区航拍项目的运行时纹理。日间和黄昏天空取自该项目使用的 `kloofendal_48d_partly_cloudy_puresky` 和 `kloppenheim_06_puresky`，路面、草地和墙面使用 `asphalt_02`、`aerial_grass_rock` 和 `concrete_wall_007` 的细节通道。以上源素材来自 Poly Haven。树冠图集来自原项目的程序化树叶数据，四个通道分别保存受光、枝叶分区、深度与透明度。

这些纹理由 `landscape3d.js` 在浏览器中加载。目录版请保留全部脚本，单文件版和网页构建均已包含材质。游戏独立绘制实时场景，无需视频文件。

## 模型来源

原始 GLB 由用户提供。模型元数据注明，建筑轮廓和地形参考 [OpenStreetMap 贡献者提供的校园数据](https://www.openstreetmap.org/way/222840628)，适用 [ODbL 1.0](https://www.openstreetmap.org/copyright)。全景影像来自中国石油大学（华东）与 720 云的[全景石大](https://www.720yun.com/vr/f83jzgyOea6)，另附[学校体育场馆资料](https://sports.upc.edu.cn/7677/list.htm)。未实测的建筑细节、遮挡面、树木和器械位置为近似复原。

模型的 WGS84 原点经纬度为 120.1708、35.94275。每单位为 1 米，X 正方向朝东，Y 正方向朝上，Z 负方向朝北。

离线包包含原始模型及其影像。对外发布前应核对相应素材的使用与分发权限。

## 人物、建筑与琴岛之眼

学生、衣饰和动作由 `actors3d.js` 生成。`architecture3d.js` 读取原模型的墙面范围、纹理坐标和层数，生成窗格、挑檐和屋顶设备。室内窗景、广场旗杆和风动效果参考唐岛湾校园航拍项目作近似还原。

[琴岛之眼](https://www.openstreetmap.org/node/8629536331) 使用 WGS84 经度 120.1692199、纬度 35.9336639。以校园模型原点换算成米后再旋转到小地图，避免南门朝向造成偏差。岸线与相邻商场参考 [海岸线](https://www.openstreetmap.org/way/15240751)、[商场建筑轮廓](https://www.openstreetmap.org/way/881584145) 和 [滑冰场轮廓](https://www.openstreetmap.org/way/881584143)。地图数据 © OpenStreetMap 贡献者，适用 [ODbL 1.0](https://www.openstreetmap.org/copyright)。

轮盘尺寸与运行参数参考 [青岛新闻网](https://www.qingdaonews.com/content/2013-12/03/content_10152967.htm) 及 [携程景点介绍](https://you.ctrip.com/sight/qingdao5/1709148.html)，总高约 68 米、36 个座舱，运行一周约 13 分 14 秒。朝向、灯带及周边建筑高度为估算。

## 主楼与光华大道

`avenue3d.js` 以南门校名石为基准，沿校园地图坐标布置主楼上部、旗前广场周边、沿街绿化和学生公寓步道。主楼挑檐、顶部开口、竖向石材窗带、校名及四个取景角度参考唐岛湾校区视频，尺寸和位置为近似值。建筑底部继续使用原模型。道路寻路和碰撞使用原来的地图与网格，新增的长椅、灯杆和绿化仅作为景观。

步道上的行人采用已有的关节动画。他们随游戏时段出现，在人行道和宿舍步道上往返，不占用学生档案，也不参与对话。窗帘、灯光与桌椅轮廓由材质程序绘制。

## 近景人物与窗内光照

`portrait3d.js` 根据头部截面和五官位置生成近景面部、发型与肩带网格。袖口和裤管按人物关节位置更新，超出近景范围的行人使用简化模型。人物均为程序生成，未采集真人肖像。

`architecture3d.js` 的窗内光照移植自唐岛湾校区视频项目的 `world.frag`，根据观察方向计算室内墙面、窗帘、书桌、显示器等不同深度的遮挡。窗内空间只供观看。阳台、空调机位、窗台和楼梯间参考视频近似重建，保留原有的建筑轮廓、入口交互和地图导航。

## 地图校准与运动场

`assets3d/district.js` 收录校外 152 栋地上建筑、26 片用地、166 段道路及校内 27 个运动场地轮廓。数据取自 [OpenStreetMap](https://www.openstreetmap.org/#map=16/35.94275/120.1708)，范围为东经 120.154° 至 120.184°、北纬 35.933° 至 35.958°。保留原始 way 编号，坐标为以米为单位的连续 x、z 值，闭合轮廓省略重复的末点。数据 © OpenStreetMap 贡献者，按 [ODbL 1.0](https://www.openstreetmap.org/copyright) 提供。

`world3d.js` 使用模型中同一批屋顶顶点与地图经纬度标定比例。向东为 x 正向，向南为 z 正向。先计算 `x = (经度 - 120.1708) × 90228.8108`、`z = (35.94275 - 纬度) × 110957.9395`，再转换为小地图的投影和朝向。`grounds3d.js` 在建立碰撞网格前，按[逸夫楼钟塔轮廓](https://www.openstreetmap.org/way/935425216)调整墙角和钟面。可运行 `node --test tests/survey.cjs` 核对模型锚点、导航与场地数据。

校外有 41 栋建筑标注层数，其他楼高为估算。运动场分区参考地图、原有航拍底图和[学校体育部场馆信息](https://sports.upc.edu.cn/7677/list.htm)。西区球场内部划分、未标注球场的用途及器材尺寸为近似值。`terraces3d.js` 依据[学校对图书馆东馆的介绍](https://news.upc.edu.cn/info/1445/121935.htm)，沿原模型三层屋面和贴图布置露台绿篱和采光天窗。模型与地图部分同源，轮廓重合程度不能验证实地尺寸和楼高。

## 建筑高度与航拍参照

`elevations3d.js` 在建立碰撞、阴影和地面索引之前调整顶点，保留平面坐标。只有部件名称、旧模型的最高点都匹配时才执行。场馆保留入口和台阶标高，东馆保留西侧步行桥。用 `node --test tests/survey.cjs` 可以检查屋面最高点、透光孔、机位和导航。以下高度采用模型外轮廓的上沿，不能替代建筑测绘。

| 建筑 | 旧模型上沿 | 调整后的模型上沿 | 依据 |
| --- | ---: | ---: | --- |
| 体育馆比赛馆 | 31.00 m | 31.40 m | [竣工报道](https://qingdaonews.com/content/2009-08/14/content_8118211.htm)给出带小数的数值，[学校体育部](https://sports.upc.edu.cn/7677/list.htm)介绍为 31 m |
| 体育馆训练馆 | 16.47 m | 23.80 m | 同一竣工报道及学校场馆楼层表。三层之间的分隔标高为估算 |
| 图书馆东馆 | 29.48 m | 25.53 m | [项目介绍](https://bp.bjkcsj.com/html/2023-03/1317.html)列出建筑高度 22.43 m。取靠山一侧玻璃底部 3.10 m 为近似起算面，叠加建筑高度。坡地室外设计标高未核实 |
| 讲堂群 | 13.47 m | 15.30 m | [青岛校区一期设计说明](https://www.dcbbs.com/p-215919.html)中弧形讲堂群的方案值 |
| 南堂 | 20.42 m | 25.20 m | 同一方案中讲堂群南侧综合教学楼的高度，按位置和五层轮廓匹配。此处指讲堂群南侧的楼，南教楼未改动 |

[校庆视频约 00:05 和 00:12 至 00:13](https://www.youtube.com/watch?v=KertxXrShz4&t=12s)可见南门双翼、光华大道中轴、文理楼窗带和主楼轮廓。[宣传片片头](https://www.youtube.com/watch?v=0ZPI_VZLd7g)用于比对入口的钢架、玻璃和挑檐。视频只供目视参考，没有将画面或音频嵌入游戏。

主楼沿用已有楼层和约 74 m 的屋盖高度。[校方资料](https://news.upc.edu.cn/xwwcs/yxdt/127.htm)提到图文信息中心 17 层，与早期方案的 15 层不符，未按方案压低塔楼。两个直径约 23 m 的孔口由原模型 `central-canopy` 的边界恢复。顶层机房按画面比例估算，最高约 83.7 m。主楼、南门和两侧窗带尚无实测尺寸。

## 教学楼与学生公寓

本次对照[学校的学生公寓介绍、外景照及楼号图](https://www.sohu.com/a/166031753_349496)、[校方建设报道](https://news.upc.edu.cn/info/1432/73044.htm)和[从南门看向校园的航拍，约 00:14](https://www.youtube.com/watch?v=KertxXrShz4&t=14s)。航拍用于辨认白色教学楼、砖红公寓等的相对位置和轮廓。近景以项目已有的外窗实拍贴图为依据。画面和楼号图都不能直接读出楼高。

平面坐标沿用 GLB 与 OpenStreetMap 的对应轮廓。下列高度为游戏中相对地面的屋面或女儿墙上沿，单位为米，未计外加的格栅、竖井和屋面设备。没有竣工测量的楼，米数保留两位小数仅用于代码回归测试。

| 建筑 | 游戏层数与屋面 | 判断依据和局限 |
| --- | --- | --- |
| [工科实验楼 E 座](https://www.openstreetmap.org/way/924350773) | 21 层，81.90 | 校方明确地上 21 层、地下 1 层。游戏只建地上部分。按原航拍屋顶纹理的格栅区反算约 70 × 24 米的塔楼，定位在东侧。裙楼暂设 3 层，布置 18 层、每层 3.8 米的上部。屋顶格栅另高约 1.7 米。裙楼层数、平移量、层高及外墙开间均有误差 |
| [留学生与培训生综合楼](https://www.openstreetmap.org/way/924350774) | 15 层，55.32 | 校方公布主楼 15 层。现有地图没有分栋高度，暂按同一屋面标高，未建地下层 |
| [特种实验楼西块](https://www.openstreetmap.org/way/924350834)和[东块](https://www.openstreetmap.org/way/924350835) | 4 和 5 层，17.82 和 21.62 | 校方说明 5 层、局部 4 层。按原模型高低关系分配至两块，保留上沿。两块的分界及屋顶采光带位置是近似值 |
| [南教楼](https://www.openstreetmap.org/way/856247224)、工科楼 A 至 D | 5 层，24.42。工科楼主楼 7 至 8 层，28.92 至 30.42 | 南教楼地图标了 5 层，保留原标高。工科楼 B 座有[校方七楼报告厅记录](https://news.upc.edu.cn/info/1446/49543.htm)，缺少其余楼的准确高度，保留高低翼差异。窗带、立柱按贴图比例重建 |
| [基础实验楼 D 区](https://www.openstreetmap.org/way/924350836) | 6 层，28.00 | [一期方案](https://m.dcbbs.com/p-215919.html)的给排水说明给出 6 层、28 米，同文技术表的数字有矛盾。将该值暂配给较高的 D 区，[北侧楼体](https://www.openstreetmap.org/way/924350837)仍为 5 层。分区匹配未获竣工图确认 |
| 1 至 9 号学生公寓 | 6 层，19.32 | 保留 1 至 3 号非对称院落和 4 至 9 号条形轮廓。[入住资料](https://youqichuyun.com/forum.php?mobile=2&mod=viewthread&tid=18337)明确 4 至 7 号六层，其余沿用原模型。1 至 3 号保留外挑阳台，4 至 9 号按成组窗处理 |
| [10 号](https://www.openstreetmap.org/way/924350815)至[17 号](https://www.openstreetmap.org/way/924350821)学生公寓 | 7 层，22.42 | 入住资料与校方外景照的两层浅色基座、四层砖红阳台和顶层相符。根据校方描述两两相连，四座过街连廊连接相邻的楼梯间。连廊端点和楼层推定，未开放桥上行走 |
| [18 号](https://www.openstreetmap.org/way/932310170)和[19 号](https://www.openstreetmap.org/way/856247223)学生公寓 | 8 层，25.52 | 校方明确为 8 层，沿用相接的 U 形轮廓。10 至 19 号都从 3.40 米起算上部，每层沿用普通公寓的 3.10 米，顶端另加 0.42 米。玻璃楼梯间、入口楼牌、阳台栏杆和晾衣为近似细节 |
| 研究生公寓 | 1、2 号保留 6 层，19.92。3 号推算为 8 层，26.36 | 校方公布[3 号楼](https://www.openstreetmap.org/way/924350843)建筑面积 28145 平方米，模型屋顶投影约 3681 平方米，比值约 7.65。暂按 8 层表现，沿用上部每层 3.22 米。地下空间、退台和地图误差都会影响这一推算 |

校准在碰撞和阴影索引建立前执行。阳台、窗排和楼梯间以同一个楼层间距生成。运行 `node --test tests/survey.cjs` 核对公寓窗排、E 座塔楼和裙楼高度、连廊及相机净空。游戏内须在室外按 G 切换视频机位，第 13 至 22 个为这组楼的近景与俯瞰。
