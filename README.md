# U.S.S. Enterprise-E · NCC-1701-E
**Single-file WebGL viewer · Sovereign-class · Star Trek: The Next Generation**
一个可以直接在浏览器打开的单文件三维页面：真实的 Enterprise-E 网格、LCARS 风格 HUD、轨道相机、蓝色主光、Bloom / ACES 后处理，以及星空与星云背景。
> **非官方粉丝项目。** Star Trek、U.S.S. Enterprise、NCC-1701-E 及相关名称的版权和商标归 Paramount / CBS 等权利方所有。本项目与权利方无关联，也未获其背书；仅供非商业展示与学习。

## 快速开始
### 本地打开
直接双击 `index.html`，用较新的 Chrome、Edge、Firefox 或 Safari 打开即可。
- 不需要本地服务器。
- 不需要联网；模型和 Three.js 都已内嵌。
- 第一次打开需要等待约 10 MB 页面加载、解压模型并上传 GPU。
- 
### 操作
| 操作 | 功能 |
| --- | --- |
| 拖拽 | 环绕旋转；**向上拖会转到舰船下方** |
| 滚轮 / 双指捏合 | 拉近 / 拉远 |
| 右键拖拽 | 侧倾（Roll） |
| `H` | 隐藏 / 显示 HUD（沉浸模式） |
| `R` | 复位 |
| `空格` | 自动环绕开关 |
| `1` / `2` / `3` / `4` | HERO / FRONT / PORT / TOP 预设视角 |
| 方向键 | 旋转视角 |
| `+` / `-` | 缩放 |
---
## 模型来源与署名
本页的三维网格来自用户提供的 ZIP：

Star Trek - The Next Generation Enterprise-E NCC-1701-E - 1306177.zip

### 原始模型
- **原始模型作者：** Metlesits Fleet Yards
- **原始模型页面：** <http://metlesitsfleetyards.deviantart.com/>
- **模型：** Sovereign-class Enterprise-E（《星际迷航》TNG 电影版）
### OBJ / STL 转换与发布
- **转换 / Thingiverse 发布：** nd4spd1919
- **Thingiverse：** <https://www.thingiverse.com/thing:1306177>
- **标题：** *Star Trek - The Next Generation Enterprise-E NCC-1701-E*
> ZIP 内的 `README.txt` 把原作者拼作 “MeslesitsFleetYards”；其 DeviantArt 账号为 **Metlesits Fleet Yards**。这里按原始链接的拼写署名。
### 模型协议
- **License: Creative Commons — Attribution（CC BY）**
- ZIP 内的 `LICENSE.txt` 写明：
  > This thing was created by Thingiverse user nd4spd1919, and is licensed under Creative Commons - Attribution
- `LICENSE.txt` 未写明具体版本号，请以 [Thingiverse 原页面](https://www.thingiverse.com/thing:1306177) 的协议声明为准。
- CC BY 协议说明：<https://creativecommons.org/licenses/by/4.0/>
- 
### 本页对模型做的修改
- 将 OBJ 转换并量化为紧凑二进制，重新居中、缩放到页面使用的单位；
- 网格数据 gzip 压缩后以 base64 内嵌进 HTML；
- ZIP 中没有 MTL / 贴图，因此没有使用原始材质；本页的船体、窗灯、引擎、偏导仪等材质均为**重新制作的程序化 PBR / 自发光材质**；
- 调整了灯光、后期、背景和相机；
- 没有修改原始模型的作者署名；页面右下角保留了模型署名信息。
**署名文本（可复制）：**
> Sovereign-class Enterprise-E model by **Metlesits Fleet Yards**; OBJ/STL conversion by **nd4spd1919** (Thingiverse thing 1306177), licensed under **Creative Commons Attribution (CC BY)**. Modified for this WebGL page (mesh conversion, re-centering, procedural materials, lighting).
---

## 作者与实现
- **项目发起 / 需求 / 视觉方向 / 维护：JLJDZZY
- **HTML / CSS / JavaScript 实现： DeepSeek Harness
- **三维模型：** Metlesits Fleet Yards（原始作者）与 nd4spd1919（OBJ/STL 转换）

## 技术说明
- **渲染：** Three.js r128 + 自定义 WebGL / GLSL 后处理；
- **模型规模：** 约 706,227 顶点、646,694 三角形、24 个材质组；
- **单文件：** Three.js、模型数据和页面代码全部内嵌，约 10 MB；
- **模型数据：** gzip + base64，运行时通过 `DecompressionStream` 解压；
- **材质：** 程序化面板、窗灯、引擎、偏导仪等；无外部贴图；
- **依赖：** 仅 Three.js r128；没有外部字体、图片或纹理请求；
- **浏览器要求：** 支持 WebGL 与 `DecompressionStream` 的现代浏览器（建议桌面 Chrome / Edge）。


### 其他静态托管
Netlify、Cloudflare Pages、Vercel 等均可直接托管这个静态 HTML。  
注意：本页约 10 MB，部分拖拽上传服务对 10 MB 单文件较敏感；失败时优先使用 GitHub Pages 或对应平台的 CLI。
---
## 第三方组件与协议
| 组件 | 作者 / 来源 | 协议 |
| --- | --- | --- |
| 页面 HTML / CSS / JS | 本仓库所有者 + DeepSeek Harness | **MIT** |
| Enterprise-E 三维网格 | Metlesits Fleet Yards；转换 nd4spd1919 | **CC BY（Attribution）** |
| Three.js r128 | Three.js Authors | **MIT** |
| Star Trek 名称、舰船设计等 IP | Paramount / CBS 等权利方 | **保留所有权利，不随本项目授权** |
### 重要说明
- **MIT 只适用于本页的代码**，不包含三维模型，也不包含 Star Trek 的底层 IP。
- **CC BY 只适用于模型作者贡献的部分**；它不会授予你对 Star Trek 商标、角色或舰船设计的额外权利。
- 如果你再分发本页，请保留模型署名、CC BY 链接和本 README 中的协议说明。
- 页面右下角的可见署名（`METLESITS FLEETYARDS / ND4SPD1919 · CC BY`）请不要删除。
---
## License
### Page code — MIT
Copyright (c) 2026 the project author (see “作者与实现” above)  
Copyright (c) 2010-2021 Three.js Authors (Three.js r128)
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
### Three.js — MIT
Three.js r128 is included under the MIT License.  
Copyright © 2010-2021 Three.js Authors.  
License: <https://github.com/mrdoob/three.js/blob/r128/LICENSE>
### 3D model — CC BY
Sovereign-class Enterprise-E model by **Metlesits Fleet Yards**; OBJ/STL conversion by **nd4spd1919** (Thingiverse thing 1306177).  
Licensed under **Creative Commons Attribution (CC BY)**.  
Original listing: <https://www.thingiverse.com/thing:1306177>  
License reference: <https://creativecommons.org/licenses/by/4.0/>
Changes made for this project: mesh conversion and re-centering, compact binary/gzip embedding, procedural material replacement, lighting and post-processing, and WebGL scene integration. No original textures were available in the supplied ZIP.
---
## 免责声明
Star Trek、U.S.S. Enterprise、NCC-1701-E 及相关名称、标志和舰船设计是 Paramount / CBS 等权利方的商标或版权作品。  
本项目是**非官方、非商业的粉丝作品**，与权利方不存在隶属、赞助或背书关系。  
模型作者与本页作者不对因使用本页面产生的任何问题承担责任。
