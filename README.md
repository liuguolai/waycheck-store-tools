# WayCheck Store Tools · 扫码枪与购买链接自检

Two free, single-file tests for people building inventory and storefront pages. Run a sample in your browser or download the HTML files for offline use. No account, package manager or upload is required.

| What went wrong? | Try it now | Offline file |
| --- | --- | --- |
| A keyboard scanner dropped the first zeros or moved focus to the next field. | [Barcode scanner test](https://waycheck-labs.xiayi-3251.chatgpt.site/barcode-scanner-test?via=github) | [scanner.html](scanner.html) |
| Two “Buy now” buttons have the same label but one links to last season’s product. | [Buy button check](https://waycheck-labs.xiayi-3251.chatgpt.site/buy-button-check?via=github) | [button.html](button.html) |

**Month-end warehouse bills** · [Free 3PL invoice reconciliation template for Excel](3pl-invoice-reconciliation/) · [海外仓拣货费与冲销核对表](3pl-invoice-reconciliation/3pl-pick-fee-check.xlsx)

[Print a Code 128 test sheet (A4 PDF)](code128-test.pdf) · [Preview the test labels](code128-test.png) · [Download both offline tools (ZIP)](https://github.com/liuguolai/waycheck-store-tools/archive/refs/tags/v1.0.0.zip)

Print at 100%. Compare the first two labels before importing inventory. Only the first should show three leading zeros. The third label begins with an uppercase A. Software decoding was checked with ZXing. Verify the printed labels on your own equipment.

On GitHub, open either HTML file and use **Download raw file**. Open the saved file in a recent desktop Chrome or Edge browser. Both tools have Chinese and English controls.

## 扫码枪没有自动提交，还是货号丢了零？

[下载 A4 测试卡](code128-test.pdf)或[查看测试码图片](code128-test.png)。原尺寸打印后依次扫 `000152`、`152`、`A000152`，预期分别为 6、3、7 个字符。第一组开头有 3 个零，第三组的零在字母后面。条码已用软件解码验证，实体设备需自行实测。

打开[扫码枪键盘自检](https://waycheck-labs.xiayi-3251.chatgpt.site/barcode-scanner-test?lang=zh&via=github)，点击输入区，用键盘输入 `000152` 并按回车，也可以用键盘模式的扫码枪扫一张已知测试标签。

- **字符数 6、前导零 3** 表明输入完整。如果业务表格仍显示 152，检查导入时是否把 SKU 当成了数值。
- **结束键为 Tab** 时，浏览器通常会把焦点移到下一项。下一次扫码前重新点选输入区。需要自动提交时，检查设备的回车后缀。
- **连续两次同码** 可能是同款两件，也可能是重复上报。结合扫码间隔，再检查是否同时接入了键盘事件和设备回调。

Use test labels only. Only the focused field handles scanner input. A temporary match token expires after 60 seconds. The tool does not store or transmit the barcode, identify the device, or test camera decoding.

## 商品上新后，页脚的购买按钮还指向旧款吗？

打开[购买链接检查器](https://waycheck-labs.xiayi-3251.chatgpt.site/buy-button-check?lang=zh&via=github)，先看两个同名购买按钮的示例，再点「修正示例」。实际使用时，保存未登录状态下的公开 HTML，拖入文件并填写商品页地址、按钮文字和预期目的地址。请勿导入后台、客户或订单资料。

Try the [sample HTML](sample.txt) with these inputs.

| Field | Value |
| --- | --- |
| Product page | `https://shop.example/items/mug` |
| Link text | `Buy now` |
| Expected target | `https://shop.example/buy/mug` |

The second link still points to the old product. Check the footer template before launching.

**上线前的最后一步**　检查结果里若有两个同名按钮，按文档顺序检查每个链接。示例中第二个在页脚。把测试副本中的 `/buy/old-mug` 改成 `/buy/mug` 再复查。链接一致后，还要用手机查看滚动到底部时，悬浮栏是否挡住按钮。

The checker reads static anchors in an inert HTML template. It does not run imported scripts, visit links, compute page layout, or test a payment.

## For projects that need more

We make both free tools. Our optional [CountDock component](https://waycheck-labs.xiayi-3251.chatgpt.site/countdock?lang=zh&via=github) adds stock counting, blind counts and CSV differences to uni-app projects. The [uni-app x Web VDOM edition](https://ext.dcloud.net.cn/plugin?id=32254) has a separate license and trial.

For a visual check, [CartBeacon](https://waycheck-labs.xiayi-3251.chatgpt.site/cartbeacon?via=github) offers a free one-page browser check at 390 and 1440 pixels for eligible public product pages. A verification meta tag is required. [中文巡检申请](https://waycheck-labs.xiayi-3251.chatgpt.site/cartbeacon?lang=zh&via=github)

[WayCheck Labs](https://waycheck-labs.xiayi-3251.chatgpt.site/about?via=github) is an independent project maintained by [@liuguolai](https://github.com/liuguolai) with AI assistance. The downloadable tools contain no paid component, private report or monitoring backend.

[维护者与支持渠道](https://waycheck-labs.xiayi-3251.chatgpt.site/about?lang=zh&via=github) · 免费工具遇到问题可在 Issues 中附上浏览器版本和虚构示例。请勿公开真实条码、订单、验证信息或报告链接。
