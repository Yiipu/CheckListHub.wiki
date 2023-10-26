参考来自[知乎](https://zhuanlan.zhihu.com/p/23478654)的文章，绘制以下 Git 图。

```mermaid
---
title: Git diagram
---
gitGraph
   commit tag:"v0.1"
   branch develop
   checkout develop
   commit
   branch fe
   checkout fe
   commit
   commit
   checkout develop
   branch be
   checkout be
   commit
   commit
   commit
   checkout develop
   merge fe
   merge be
   commit
   branch release
   checkout release
   commit
   commit
   commit
   checkout main
   merge release tag:"v1.0"
```

- `main` 分支被部署到生产环境
- `develop` 分支用于分离生产与开发、定义前后端接口。不要在 `develop` 上直接进行开发，请参考下一条
- `fe` 和 `be` 分支从 `develop` 捡出，分别负责前端/后端开发
- `release` 分支用于部署前的测试和简单的 debug