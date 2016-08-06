## 为什么采用原生 SASS 和 Compass？

项目初期有考虑过使用 NodeJs 版本的 SASS 和 Compass 代替原生版本，这样可以减少环境配置。但当项目的 SCSS 文件量开始增多时，Nodejs 版本的编译速度明显要逊色于原生版本，另外 Compass 的 NodeJs 版本并非由官方所出，目前也有一段较长时间没有更新，综合考虑下决定使用原生版本的 SASS 和 Compass。