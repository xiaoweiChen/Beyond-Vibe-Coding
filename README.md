# Beyond Vibe Coding

*From Coder to AI-Era Developer*

<a href=""><img src="cover.png" height="256px" align="right"></a>

* 作者：[Addy Osmani](https://addyosmani.com/)
* 译者：陈晓伟
* 版本: 2025年9月23日

> [!IMPORTANT]
> 翻译是译者用自己的思想，换一种语言，对原作者想法的重新阐释。鉴于我的学识所限，误解和错译在所难免。如果你能买到本书的原版，且有能力阅读英文，请直接去读原文。因为与之相较，我的译文可能根本不值得一读。
>
> — 云风，程序员修炼之道第2版译者

## 本书概述

What is Vibe Coding? "Vibe coding" is a playful approach to development that relies on high-level prompting. You give broad instructions, accept AI suggestions, and focus on the overall "vibe" of the project rather than implementation details.

AI is transforming software development, shifting programmers from writing code to collaborating with AI in an intent-driven workflow. Vibe coding—a prompt-first, exploratory approach where you describe what you want in natural language and let a large language model fill in the blanks—represents a radical shift in the developer's role from writing code todirecting it. However, vibe coding comes with a serious caveat: Like a high-speed exploratory vehicle, it can take you off the beaten path quickly. Beyond Vibe Coding: From Coder to AI-Era Developer explores how AI-powered coding assistants like GitHub Copilot and OpenAI Codex are reshaping the way we build software, from automating routine coding tasks to influencing architecture and design decisions.

Written by Addy Osmani, this guide provides developers, tech leads, and organizations with practical strategies to integrate AI into their workflows effectively. Learn how to formulate clear goals and constraints for the AI, review AI-generated code critically, and integrate those pieces into a coherent whole. Whether you're adopting AI tools today or preparing for the future of software engineering, this book offers insights and hands-on examples to keep your skills sharp in this evolving landscape.

* Understand how AI-assisted development is reshaping programming

* Master techniques for refining, validating, and debugging AI-generated code, and understand how and why LLM generations can go wrong

* Explore multiagent coding systems and AI-driven software workflows

* Future-proof your career by adapting to AI's growing role in development

**关于本书**

Software development exists on a spectrum today – from rapid prototyping with vibe coding that embraces the "vibe" of AI collaboration, to disciplined AI-assisted engineering that weaves artificial intelligence strategically into every phase of the software development lifecycle. This book is your guide to navigating that entire spectrum with intention and expertise.

Vibe coding represents one end: the art of collaborating with AI for rapid iteration, exploration, and creative problem-solving. It's about harnessing AI's speed to compress the distance between vision and working prototype, perfect for experimentation and learning new domains. But vibe coding is not reckless abandon – it's a skill that requires knowing when to let AI take the lead and when to step back in.

AI-assisted engineering occupies the other end: a disciplined methodology for integrating AI throughout serious software development under clear constraints and quality gates. It's about leveraging AI while maintaining the rigor, security, and maintainability that production systems demand.

The reality? Most experienced developers operate fluidly across this spectrum, choosing their approach based on context, constraints, and consequences. This book teaches you to do the same.

If you've been building software for years, you'll discover how to harness AI's capabilities without surrendering the judgment and craft that make you valuable. You'll learn to delegate mechanical work while elevating your role to architect, curator, and strategic decision-maker. Whether you're rapidly prototyping a weekend project or architecting enterprise systems, you'll know exactly where on the spectrum to operate.

If you're feeling the friction between having bold ideas and implementing them, this book shows you how AI can dramatically reduce that gap - but only when wielded with the right mindset and techniques.

This isn't a beginner's programming guide. While AI makes coding more accessible, using it effectively still demands the engineering judgment that comes from experience. Think of this as advanced training for developers ready to evolve beyond traditional keyboard-driven programming toward a new paradigm of human-AI collaboration.

You'll explore how different domains and project phases call for different approaches along the spectrum. Learn when vibe coding accelerates innovation and when AI-assisted engineering ensures reliability. Understand how to structure teams and maintain code quality when a single engineer can produce what once required entire teams. Master the art of prompt engineering, code curation, and the crucial skill of knowing when to trust AI and when to take back control.

The future belongs to developers who can fluidly navigate this spectrum - those who know how to collaborate with AI while remaining irreplaceably human. Your ability to design systems, empathize with users, and make nuanced judgment calls that align software with reality will only become more valuable, not less.

You'll explore how different domains and project phases call for different approaches along the spectrum. Learn when vibe coding accelerates innovation and when AI-assisted engineering ensures reliability. Understand how to structure teams and maintain code quality when a single engineer can produce what once required entire teams. Master the art of prompt engineering, code curation, and the crucial skill of knowing when to trust AI and when to take back control.

The future belongs to developers who can fluidly navigate this spectrum - those who know how to collaborate with AI while remaining irreplaceably human. Your ability to design systems, empathize with users, and make nuanced judgment calls that align software with reality will only become more valuable, not less.

## 作者简介

Addy Osmani is a senior engineering leader at Google, where he works on developer experience, performance, and AI-powered software development tools. He has 25 years of industry experience building web technologies and has authored multiple books on software engineering best practices.

Addy has worked extensively with AI-driven developer tools, testing and evaluating emerging platforms like Cursor, Cline, Copilot, Bolt, v0, Lovable, and Claude Code. His writing on AI-assisted software development has influenced thousands of developers, and his leadership at Google Chrome has helped shape the future of web performance and AI-augmented developer workflows.

This book distills his deep expertise in software engineering and his hands-on experience with AI-powered coding assistants, offering developers practical strategies to integrate AI into their daily workflow and adapt to the rapidly changing landscape of software development.

## 本书相关

* Github翻译地址：https://github.com/xiaoweiChen/Beyond-Vibe-Coding

* O'reilly英文版：https://www.oreilly.com/library/view/beyond-vibe-coding/9798341634749/

* O'reilly中文版(AI)：https://www.oreilly.com/library/view/chao-yue-vibebian-cheng/9798341667020/

> [!NOTE]
> 译版在Release中提供生成好的PDF文件以供下载，若需要其他格式请自行安装第三方工具(比如：Calibre)进行转换

> [!TIP]
> 译文的LaTeX 环境配置：https://www.cnblogs.com/1625--H/p/11524968.html
>
>  * 禁用拼写检查：https://blog.csdn.net/weixin_39278265/article/details/87931348
>
>  * 使用xelatex编译时需要添加`-shell-escape`和`-8bit`选项，例如：
>
>    `xelatex -synctex=1 -interaction=nonstopmode -shell-escape -8bit "book".tex`
>
>  * 为了内容中表格和目录索引能正常生成，至少需要连续编译两次
>
>  * Latex中的中文字体([思源宋体](https://github.com/notofonts/noto-cjk/releases))和英文字体([Hack](https://github.com/source-foundry/Hack-windows-installer/releases/tag/v1.6.0))，需要安装后自行配置。如何配置请参考主book/css.tex顶部关于字体的信息。
>
> vscode中配置LaTeX：https://blog.csdn.net/Ruins_LEE/article/details/123555016
