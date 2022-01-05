**Flybirds**是基于BDD模式的前端UI自动化测试框架,提供了一系列开箱即用的工具和完善的文档。

* 基于Behave，实现BDD中“自然语言测试用例文档”和“自动化测试代码”关联需要用到支持BDD工具。
* 基于Airtest，实现BDD中“测试用例能在自动化测试平台上执行”需要用到UI自动化测试框架。
* 基于multiple-cucumber-html-reporter，实现可视化的测试报告

![architecture](images/architecture.png)

## 特性

使用**Flybirds**你能够完成大部分的手机端自动化操作，以下是一些帮助入门的特性描述：

* 基于BDD模式，类自然语言语法
* 支持自动化APP操作、表单提交、UI元素校验、键盘输入、Deeplink跳转等
* 默认支持英文、中文两种语言，支持更多语言扩展
* 插件式设计，支持用户自定义自动化扩展
* 提供cli脚手架，快速搭建项目
* 提供html报告

### 基于BDD模式的测试用例
* 中文测试用例
![featureCN](images/feature_zhCN.png)

* 英文测试用例
![feature_en](images/feature_en.png)

### 提供了常用的语句模板,方便开箱即用
> 以下是部分模版，[更多模版](https://github.com/ctripcorp/flybirds/blob/main/docs/casedsl_zhCN.md)

|  语句模板	  | 语义  |
|  :----      | :----  |
| **跳转到 []**     | 跳转到指定的url地址 |
| **等待 [] 秒**     | 等待一段时间 |
| **页面渲染完成出现元素 []**    | 进入新的页面时检查指定元素是否渲染完成 |
| **点击 []**     | 点击指定属性的元素 |
| **在 [] 中输入 []**     | 在指定选择器中输入字符串 |
| **向 [] 查找 [] 的元素**    | 向指定方向查找指定属性的元素 |
| **全屏向 [] 滑动 []**    | 全屏向指定方向滑动指定距离 |
| **存在 [] 的文案**      | 检查页面中存在指定的字符串|
| **存在 [] 的元素**     | 检查页面中存在指定属性的元素 |
| **元素 [] 消失**     | 检查页面中指定属性的元素在指定时间内消失 |
| **全屏截图**     | 保存当前屏幕图像 |
| **开始录屏**      | 开始录制视频 |
| **结束录屏**      | 结束录制视频 |
| **安装APP []**      | 安装APP |
| **启动APP []**      | 启动APP |
|   -----  | ----- |

### 接下来，了解下安装使用的具体步骤

1. **使用`pip`安装flybirds框架，过程中会自动安装所需的 [依赖包](https://github.com/ctripcorp/flybirds/blob/main/docs/relate_zhCN.md)**

```bash
pip install flybirds
```
2. **使用脚手架创建项目**

```bash
flybirds create 
```
![clicreate](images/clicreate.png)

为了帮助使用，项目创建时，还会在test目录下生成演示features，方便用户参考编写用例。

**项目结构**
- config：配置文件
- features：测试用例feature文件
- pscript：自定义的扩展脚本
- report：测试报告

**提供了丰富的配置项,可参考[帮助文档](https://github.com/ctripcorp/flybirds/blob/main/docs/demoproject_zhCN.md)进行配置**

必须配置项：deviceId packageName。连接IOS设备时，必须额外配置webDriverAgent、platform。

![configimg](images/confignew.png)

3. **运行测试，默认运行features目录下所有文件**

```bash
flybirds run 
```
> 运行前，请确保配置的测试设备能够正常连接并下载安装测试应用包：[设备连接常见问题](https://github.com/ctripcorp/flybirds/blob/main/README.md)

最终会得到类似如下的测试报告，对于失败用例，配置项`failRerun`为"true"时会自动重跑失败的case
![report](images/report.png)

