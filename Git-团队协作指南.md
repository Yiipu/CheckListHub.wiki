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
   branch feature-login
   checkout feature-login
   commit
   commit
   checkout develop
   branch feature-search
   checkout feature-search
   commit
   commit
   commit
   checkout develop
   merge feature-login
   merge feature-search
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
- `develop` 分支用于分离生产与开发，但是不要在 `develop` 上直接进行开发，请参考下一条
- `feature-[name]` 分支从 `develop` 捡出，开发一个单独的功能