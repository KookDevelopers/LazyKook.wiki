此页面将指导您如何处理卡片消息
---
> 可以直接使用任意jackson的mapper做序列化和反序列化。CardMessage支持序列化但不支持反序列化，Card全部支持。
### 解析
通过`Card`消息的原始json内容转为代码可操作的实例对象
- 相关用法: CardMessage(cards)
```kotlin
import me.huanmeng.lazykook.mapper
import me.huanmeng.lazykook.message.Card
import me.huanmeng.lazykook.message.CardMessage

val jsonArrayStr =
            "[{\"type\":\"card\",\"theme\":\"secondary\",\"size\":\"lg\",\"modules\":[{\"type\":\"section\",\"text\":{\"type\":\"kmarkdown\",\"content\":\"KOOK是最好的~~语音~~软件:smile:\"}},{\"type\":\"section\",\"text\":{\"type\":\"plain-text\",\"content\":\"您是否认为\\\"KOOK\\\"是最好的语音软件？\"},\"mode\":\"right\",\"accessory\":{\"type\":\"button\",\"theme\":\"primary\",\"text\":{\"type\":\"plain-text\",\"content\":\"完全同意\"}}},{\"type\":\"header\",\"text\":{\"type\":\"plain-text\",\"content\":\"KOOK：一款出色的文字、语音与组队工具\"}},{\"type\":\"divider\"},{\"type\":\"context\",\"elements\":[{\"type\":\"plain-text\",\"content\":\"KOOK气氛组，等你一起来搞事情\"},{\"type\":\"image\",\"src\":\"https://img.kaiheila.cn/assets/2021-01/7kr4FkWpLV0ku0ku.jpeg\"},{\"type\":\"image\",\"src\":\"https://img.kaiheila.cn/assets/2021-01/7kr4FkWpLV0ku0ku.jpeg\"},{\"type\":\"image\",\"src\":\"https://img.kaiheila.cn/assets/2021-01/7kr4FkWpLV0ku0ku.jpeg\"}]}]}]"
val cards = mapper.readValue(jsonArrayStr, object : TypeReference<List<Card>>() {})
println(CardMessage(cards))
```

### 转为原始内容
```kotlin
mapper.writeValueAsString(cardMessage)
```