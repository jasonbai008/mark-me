<template>
  <div class="gear-wrapper hide">
    <div class="gear" @click="togglePanel">
      <!-- 齿轮图标 -->
      <svg
        t="1699084328443"
        class="icon"
        viewBox="0 0 1024 1024"
        version="1.1"
        xmlns="http://www.w3.org/2000/svg"
        p-id="2538"
        width="28"
        height="28"
      >
        <path
          d="M709.120628 168.96328c56.214584 33.217708 126.482813 34.495313 183.975001 3.832812 45.99375 51.104167 80.489063 112.429167 102.208334 177.58698-89.432292 56.214584-114.984376 175.031772-58.769792 264.464064 15.33125 24.274479 35.772917 43.438542 58.769792 58.769792-11.498438 33.217708-25.552083 63.880209-42.160938 94.542709-16.608854 29.384896-37.050521 57.492188-60.047396 83.044271-93.265105-48.548959-209.527084-12.776042-258.076043 80.489063-12.776042 25.552083-20.441667 52.381771-21.719271 81.766667a500.820836 500.820836 0 0 1-204.416667 0c-3.832813-106.041146-93.265105-187.807813-198.028647-183.975001-28.107292 1.277604-56.214584 8.943229-81.766667 21.719271-45.99375-51.104167-80.489063-112.429167-102.208334-177.58698C116.312292 617.402344 143.14198 499.86276 86.927396 410.430468c-15.33125-24.274479-35.772917-44.716146-58.769792-60.047396 10.220833-33.217708 24.274479-63.880209 42.160938-93.265104 16.608854-29.384896 37.050521-57.492188 60.047396-84.321876 93.265105 48.548959 209.527084 12.776042 258.076043-80.489063 12.776042-25.552083 20.441667-52.381771 21.719271-81.766667a500.820836 500.820836 0 0 1 204.416667 0c2.555208 66.435417 38.328125 126.482813 94.542709 158.422918z"
          fill="#2F77F1"
          p-id="2539"
        ></path>
        <path
          d="M511.091981 704.279428c-106.041146 0-191.640626-85.59948-191.640625-191.640626s85.59948-191.640626 191.640625-191.640626 191.640626 85.59948 191.640626 191.640626-85.59948 191.640626-191.640626 191.640626z m0-332.177085c-77.933855 0-140.536459 62.602604-140.536459 140.536459s62.602604 140.536459 140.536459 140.536459 140.536459-62.602604 140.536459-140.536459-62.602604-140.536459-140.536459-140.536459z"
          fill="#AFFCFE"
          p-id="2540"
        ></path>
      </svg>
    </div>
    <div class="panel">
      <!-- 工具按钮 -->
      <el-button color="#4999dd" :icon="Link" @click="insertLink"
        >插入链接</el-button
      >
      <el-button color="#4999dd" :icon="Grid" @click="insertTable"
        >插入表格</el-button
      >
      <el-button color="#9B59B6" :icon="Picture" @click="insertImage"
        >插入图片</el-button
      >
      <el-button color="#2C3E50" :icon="EditPen" @click="insertCode"
        >插入代码</el-button
      >
      <el-button
        type="warning"
        :icon="Document"
        :disabled="transforming"
        @click="transformMarkdown"
        >改成 MD</el-button
      >
      <el-button type="warning" :icon="Document" @click="exportMarkdown"
        >导出 MD</el-button
      >
      <el-button type="success" :icon="Download" @click="exportHTML"
        >导出 html</el-button
      >
      <el-button type="primary" :icon="Printer" @click="print"
        >导出 PDF</el-button
      >
    </div>
  </div>
</template>

<script>
import {
  Link,
  Grid,
  Picture,
  EditPen,
  Download,
  Printer,
  Document,
} from "@element-plus/icons-vue";

export default {
  name: "toolbar",
  components: {},
  props: {},
  data() {
    return {
      Link,
      Grid,
      Picture,
      EditPen,
      Download,
      Printer,
      Document,
      transforming: false, // 防止重复点击「改成 MD」
    };
  },
  computed: {},
  mounted() {},
  methods: {
    togglePanel() {
      document.querySelector(".gear-wrapper").classList.toggle("hide");
    },
    print() {
      window.print();
    },
    async transformMarkdown() {
      // 把右侧原文交给 Gemini，流式写回 Markdown；正文不得改写
      if (this.transforming) {
        return;
      }
      const textarea = document.querySelector(".inputArea textarea");
      if (!textarea) {
        return;
      }
      const content = textarea.value;
      if (!content.trim()) {
        this.$message.warning("右侧没有可转换的内容");
        return;
      }

      this.transforming = true;
      this.$emit("setLoading", true);
      this.$emit("updateContent", ""); // 先清空右侧，再写入流式结果

      let result = "";
      try {
        const response = await fetch(
          "https://freeapi.jasonbai.dpdns.org/v1/chat/completions",
          {
            method: "POST",
            headers: {
              "Content-Type": "application/json",
            },
            body: JSON.stringify({
              model: "gemini-3.5-flash-lite",
              stream: true,
              temperature: 0.1,
              messages: [
                {
                  role: "system",
                  content: [
                    "你是专业的 Markdown 排版美化助手。任务：把用户原文整理成结构清晰、层次分明、预览好看的 Markdown。",
                    "",
                    "【内容铁律——绝对不可违反】",
                    "- 所有文字、数字、标点、专有名词、链接、代码、公式必须与原文完全一致。",
                    "- 禁止增删、改写、翻译、润色、概括、补全、纠错、合并或拆分句子。",
                    "- 禁止添加原文没有的标题文字、说明、注释、总结、emoji、分隔线文案。",
                    "- 只能改变「怎么排」，不能改变「写了什么」。",
                    "",
                    "【排版必须尽量美化】",
                    "在不改动任何原文词句的前提下，充分使用 Markdown 语法把版式做漂亮：",
                    "1. 标题：按原文已有层级用 # / ## / ###，段前空一行；不要发明新标题。",
                    "2. 段落：合理空行，避免整篇挤成一块；短句列表化（原文已是条目时用 - 或 1.）。",
                    "3. 强调：原文已加粗/斜体处用 ** ** 或 * *；不要自行给普通词加粗。",
                    "4. 引用：原文明显是引用、备注、口号时用 >。",
                    "5. 代码：代码、命令、路径、JSON 用围栏代码块并标注语言；行内标识符用 `code`。",
                    "6. 表格：原文已是行列对照、字段列表时转成对齐的 Markdown 表格。",
                    "7. 链接与图片：URL 写成 [原文锚文本](url)；图片用 ![原文说明](url)。",
                    "8. 分隔：大段落之间必要时用 ---，不要堆砌。",
                    "9. 空格与换行：中英文、数字与单位间按原文；只整理换行与缩进，不改字。",
                    "",
                    "【输出】",
                    "只输出美化后的 Markdown 正文。不要开场白、不要解释、不要用 ```markdown 包裹全文。",
                  ].join("\n"),
                },
                {
                  role: "user",
                  content:
                    "请把下面全文排版成美观的 Markdown。记住：一个字都不能改，只美化格式。\n\n---\n\n" +
                    content,
                },
              ],
            }),
          }
        );

        if (!response.ok || !response.body) {
          throw new Error("请求失败");
        }

        const reader = response.body.getReader();
        const decoder = new TextDecoder("utf-8");
        let buffer = "";

        const appendDelta = (line) => {
          const trimmed = line.trim();
          if (!trimmed.startsWith("data:")) {
            return;
          }
          const data = trimmed.slice(5).trim();
          if (!data || data === "[DONE]") {
            return;
          }
          try {
            const json = JSON.parse(data);
            const delta = json.choices?.[0]?.delta?.content || "";
            if (delta) {
              result += delta;
              this.$emit("updateContent", result);
            }
          } catch (e) {
            // 半包 JSON 等解析失败时跳过该行
          }
        };

        while (true) {
          const { done, value } = await reader.read();
          if (done) {
            break;
          }
          buffer += decoder.decode(value, { stream: true });
          const lines = buffer.split("\n");
          buffer = lines.pop() || "";
          lines.forEach(appendDelta);
        }
        appendDelta(buffer); // 处理末尾未换行的最后一包

        if (!result.trim()) {
          throw new Error("空结果");
        }

        // 去掉模型偶尔包在最外层的 ```markdown 围栏
        const unwrapped = result
          .replace(/^```(?:markdown|md)?\s*\n/i, "")
          .replace(/\n```\s*$/, "");
        if (unwrapped !== result) {
          result = unwrapped;
          this.$emit("updateContent", result);
        }
      } catch (e) {
        this.$message.error("转换失败，请稍后重试");
        this.$emit("updateContent", content); // 失败一律还原转换前的原文
      } finally {
        this.transforming = false;
        this.$emit("setLoading", false);
      }
    },
    async askExportFileName(ext) {
      const defaultName = `mark-me-down-${this.getFormattedDate()}`;
      try {
        const { value } = await this.$prompt("请输入导出的文件名", "导出文件", {
          confirmButtonText: "导出",
          cancelButtonText: "取消",
          inputValue: defaultName,
          inputPlaceholder: "文件名（可不带后缀）",
          inputValidator: (val) => {
            if (!val || !String(val).trim()) {
              return "文件名不能为空";
            }
            return true;
          },
        });
        let name = String(value).trim().replace(/[\\/:*?"<>|]/g, "_");
        if (!name.toLowerCase().endsWith(ext)) {
          name += ext;
        }
        return name;
      } catch {
        return "";
      }
    },
    async exportMarkdown() {
      // 获取文本域中的 Markdown 内容
      const textarea = document.querySelector(".inputArea textarea");
      if (!textarea) {
        return;
      }
      const content = textarea.value;
      const fileName = await this.askExportFileName(".md");
      if (!fileName) {
        return;
      }

      // 创建 Blob 对象并触发下载
      const blob = new Blob([content], { type: "text/markdown;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = fileName;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    },
    async exportHTML() {
      const fileName = await this.askExportFileName(".html");
      if (!fileName) {
        return;
      }

      // 获取预览区域的 HTML 内容
      const content = document.querySelector(".output").innerHTML;

      // 构建完整的 HTML 模板，包含内联样式
      const html = `
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MarkMe 导出文档</title>
    <!-- 使用 CDN 样式，减少导出文件的体积 -->
    <link rel="stylesheet" href="https://unpkg.com/github-markdown-css/github-markdown.css">
    <link rel="stylesheet" href="https://unpkg.com/highlight.js/styles/atom-one-dark.css">
    <style>
        /* 基础样式 */
        body {
            box-sizing: border-box;
            min-width: 200px;
            max-width: 980px;
            margin: 0 auto;
            padding: 45px;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
            line-height: 1.5;
            word-wrap: break-word;
        }
        @media (max-width: 767px) {
            body { padding: 15px; }
        }
    </style>
</head>
<body class="markdown-body">
    ${content}
</body>
</html>`;

      const blob = new Blob([html], { type: "text/html" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = fileName;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    },
    getFormattedDate() {
      const date = new Date();
      const year = date.getFullYear();
      const month = String(date.getMonth() + 1).padStart(2, "0");
      const day = String(date.getDate()).padStart(2, "0");
      const hours = String(date.getHours()).padStart(2, "0");
      const minutes = String(date.getMinutes()).padStart(2, "0");
      const seconds = String(date.getSeconds()).padStart(2, "0");
      return `${year}_${month}_${day}-${hours}_${minutes}_${seconds}`;
    },
    insertCode() {
      // 插入代码
      let newStr = "```js\nconsole.log('Vue2 is the best framework.')\n```";
      this.$emit("updateContent", this.genNewContent(newStr));
    },
    insertLink() {
      // 插入链接
      let newStr = `[超链接](https://bai-mark.netlify.app)`;
      this.$emit("updateContent", this.genNewContent(newStr));
    },
    insertImage() {
      // 插入图片
      let newStr = `![Image](https://bai-mark.netlify.app/favicon.png)`;
      this.$emit("updateContent", this.genNewContent(newStr));
    },
    insertTable() {
      // 插入表格
      let newStr = `| Item | Link Address |
| :--------:   | :-----  |
| Home Page | [https://jasonbai.dpdns.org](https://jasonbai.dpdns.org) |
| My Blog | [https://blog.jasonbai.dpdns.org](https://blog.jasonbai.dpdns.org) |  `;

      this.$emit("updateContent", this.genNewContent(newStr));
    },
    genNewContent(str) {
      // 获取文本域对象
      let textarea = document.querySelector(".inputArea textarea");
      // 获取光标位置
      let position = textarea.selectionStart;
      let oldStr = textarea.value;
      // 插入字符串
      let resultStr = oldStr.slice(0, position) + str + oldStr.slice(position);
      return resultStr;
    },
  },
  watch: {},
};
</script>

<style scoped lang='scss'>
.gear-wrapper {
  position: fixed;
  top: 50px;
  right: 0px;
  transition: all 0.3s;
  border-bottom-left-radius: 8px;
  box-shadow: -6px 0px 10px #ccc;
  background: #fff;

  &.hide {
    transform: translateX(100%);
  }
}

.gear {
  width: 28px;
  height: 28px;
  padding: 7px 10px;
  border-top-left-radius: 8px;
  border-bottom-left-radius: 8px;
  position: absolute;
  top: 0;
  left: -48px;
  background: #fff;
  cursor: pointer;
  box-shadow: -6px 0px 10px #ccc;

  svg {
    animation: rotate 2.5s linear infinite;
  }
}

@keyframes rotate {
  0% {
    transform: rotate(0);
  }

  100% {
    transform: rotate(360deg);
  }
}

.panel {
  background-color: #fff;
  padding: 10px;
  box-sizing: border-box;
  border-bottom-left-radius: 8px;

  .el-button {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 10px;
    margin-left: 0;
    width: 100%;
    color: #fff;
    border: none;
    :deep(.el-icon) {
      font-size: 18px;
    }
    /* 解决文字与图标对齐问题 */
    :deep(span) {
      display: inline-flex;
      align-items: center;
      line-height: 1.5;
    }
  }
  .el-button:last-child {
    margin-bottom: 0;
  }
}

@media screen and (max-width: 768px) {
  .gear-wrapper {
    display: none;
  }
}
</style>