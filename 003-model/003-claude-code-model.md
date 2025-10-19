# Claude Code账号被禁？先别哭，试试对接国产模型

---
author: 佛喜酱的AI实践
title: Claude Code账号被禁？先别哭，试试对接国产模型
description: 最近几个月Claude Code的风很大，而且越用Claude Code后劲越大，每天早上起来就开始鞭策大模型给我打工。但是有时候账号一早起来发现被禁，真的很头疼。于是痛定思痛对接国产模型，发现编码能力GLM出乎意外地能抗打，而且有时候竟然比Sonnet还好用。本文将分享如何快速将Claude Code切换到国产模型，解决账号被封禁的困扰。
tags:
  - Claude Code
  - 国产模型
categories:
  - AI
  - 开发工具
---

## 为什么要对接国产模型？

**这不是一个可选项，而是每个Claude Code用户的必备生存技能！**

在使用Claude Code的过程中，之前就碰到过账号被封禁的情况，那种体验真的非常痛苦。早上醒来准备开始一天的工作，突然发现AI助手无法连接，重要项目陷入停滞，这种感觉让人焦虑不已。虽然后续又重新买了一个账号，但这次经历让我深刻意识到一个残酷的现实：账号被封禁不是"会不会发生"的问题，而是"什么时候发生"的问题。

很多人都有侥幸心理，认为自己的账号应该不会被封，但现实是账号被禁往往没有任何预警，申诉成功率极低，基本上等于重新购买。这不仅仅是金钱损失，更重要的是时间成本和项目进度的影响。试想一下，当你正在处理紧急项目修复时，突然失去AI助手支持，那种无助感会严重影响工作效率和项目交付。

而国产模型的出现完美解决了这个后顾之忧。更重要的是，GLM4.6的编码能力真的让人惊喜，在复杂逻辑推理、代码生成方面表现优异，甚至某些场景下优于Claude Sonnet。加上500万免费tokens的额度、更快的响应速度和更稳定的网络连接，这简直是开发者的福音。

## 获取API Key

当前支持与Claude Code对接的国产模型有 Deepseek、Zhipu GLM、Kimi 等。

我这里使用的是 GLM 模型，主要是注册 GLM 实名认证之后就可以获取免费 500 万 tokens，真香呀😄。

官网地址：https://bigmodel.cn/usercenter/settings/auth

![zhipu](zhipu.png)

获取到 GLM 模型的 API Key 之后，使用 claude-config 项目一键就可以切换到国产模型啦。

## 使用claude-config配置工具

项目地址：https://github.com/ooneko/claude-config

```bash
# 安装claude-config配置工具
go install github.com/ooneko/claude-config/cmd/claude-config@latest

# 安装claude-code魔法配置
claude-config install

# 通过配置 ~/.claude/settings.json 切换到国产模型
claude-config ai on ZhiPu
```
![配置国产模型](配置国产模型.png)

查看配置 `~/.claude/settings.json`：

默认是 GLM4.5，现在出了 GLM4.6，可以直接改成 4.6。

![配置国产模型2](配置国产模型2.png)

启动 Claude Code，就可以看到已经切换到国产模型 GLM 了。

![配置启动](配置启动.png)

## GLM4.6 国产模型体验

上一篇的实战例子就是使用的GLM4.6模型： [使用Claude Code 从单人编程到专属AI团队协作](../002-config/002-claude-code-config-magic.md)

## 总结

通过对接国产模型，我们可以有效解决 Claude Code 账号被封禁的问题。GLM 模型不仅提供了充足的免费额度，在编码能力上也表现出色。使用 claude-config 工具可以轻松切换不同的模型，让我们的开发工作更加顺畅。

如果你也遇到了类似的账号问题，不妨试试国产模型，也许会有意想不到的惊喜。

希望本文对你有所帮助，想了解更多AI实践，关注我的同名公众号:)，定期分享AI实战，一起探索AI的无限可能！




