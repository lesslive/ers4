
## 基础运行规则
- 渲染使用前台执行，不使用后台任务；
- 涉及WebGL/Three.js时，本地渲染优先考虑gl=angle;
- 对SVG/MUsicXML等结构化素材，优先直接解析文件，不要仅为了获取几何坐标启动浏览器。
## WorkBuddy 环境兼容性
- 如果出现bundle.js ENoENT、The bundler completed without emitting bundle.js等错误，先检查Bundle是否正常生成JS文件，并排查WorkBuddy注入的NODE_OPTIONS是否造成兼容性冲突，不要直接认定是沙箱权限问题。
- 如果确认NODE_OPTIoNs与Remotion构建存在兼容性冲突，可根据当前操作系统，尝试仅对本次Remotion命令临时清除NODE_OPTIONS，不修改全局环境变量。
- 如果ChromeHeadlessShell缺失、版本不匹配或下载失败，按Remotion官方方式单独处理，不要与Bundle故障混为一谈。
- 环境问题与动画代码问题分开判断，不要为了环境问题盲目重构动画、重装依赖或反复尝试无效的workaround。
## 备用渲染方案
- 如果WorkBuddy内仍无法正常渲染，请停止重复排查，提供适合当前操作系统、可直接在本机终端执行的完整Remotion渲染命令，包含项目路径、Composition、输出路径及必要参数。
- 手动渲染完成后，再继续读取产物，完成QA、修改和后续制作。