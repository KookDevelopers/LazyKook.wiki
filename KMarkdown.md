此页面将指导您如何处理KMarkdown文本内容
---
### 解析
通过`KMarkdown`的原始文本转为代码可操作的实例对象
- 相关用法: KMarkdown(contents)

```kotlin
val contents = KMarkdownContent.parseMarkdown(
    "KOOK是最好的~~语音~~软件\n" +
            "专属游戏玩家的*文字、语音和组队工具*\n" +
            "`/help`\n" +
            "**KOOK**\n" +
            "(spl)Talk is cheap.Make it happen.(spl)\n" +
            "```js\n" +
            "function factorial(n, total) {\n" +
            "    if (n === 1) return total;\n" +
            "    return factorial(n - 1, n * total);\n" +
            "}\n" +
            "                \n" +
            "factorial(5)\n" +
            "```\n" +
            "---\n" +
            "> Talk is cheap.\n" +
            "Make it Happen.\n" +
            "\n" +
            "专属游戏玩家的*文字、语音和组队工具*"
)
```
<details>
<summary>结果</summary>

> KMarkdownContent(type=RAW, content=KOOK是最好的, attribute=null, child=[])
> 
> KMarkdownContent(type=STRIKE, content=语音, attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=软件
> 专属游戏玩家的, attribute=null, child=[])
> 
> KMarkdownContent(type=ITALIC, content=文字、语音和组队工具, attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=
> , attribute=null, child=[])
> 
> KMarkdownContent(type=LINE_CODE, content=/help, attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=
> , attribute=null, child=[])
> 
> KMarkdownContent(type=BOLD, content=KOOK, attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=
> , attribute=null, child=[])
> 
> KMarkdownContent(type=SPOILER, content=Talk is cheap.Make it happen., attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=
> , attribute=null, child=[])
> 
> KMarkdownContent(type=CODE_BLOCK, content=js
> function factorial(n, total) {
> if (n === 1) return total;
> return factorial(n - 1, n * total);
> }
> 
> factorial(5), attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=
> , attribute=null, child=[])
> 
> KMarkdownContent(type=DIVIDER, content=, attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=
> , attribute=null, child=[])
> 
> KMarkdownContent(type=QUOTE, content=Talk is cheap.
> Make it Happen., attribute=null, child=[])
> 
> KMarkdownContent(type=RAW, content=专属游戏玩家的, attribute=null, child=[])
> 
> KMarkdownContent(type=ITALIC, content=文字、语音和组队工具, attribute=null, child=[])
</details>

### 转为原始内容
```kotlin
val rawContent = contents.joinToString("") { it.type.toRaw(it.content, it.attribute) }
```
