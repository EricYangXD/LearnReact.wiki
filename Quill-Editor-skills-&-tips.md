# 记录Quill编辑器使用时遇到的一些问题

## 基本用法

|> Quill在Vue上有vue-quill-editor和Vue2Editor，都是Quill衍生出来的适用于Vue的库，对于React则一般直接使用Quill即可，此处是在Vue中直接使用Quill。

```vue
<template>
  <div class="quill-editor">
    <div id="editor" ref="editor"></div>
  </div>
</template>

<script lang="ts">
import { Component, Vue, Prop, Watch, Emit, Ref } from 'vue-property-decorator';
import Quill, { QuillOptionsStatic } from 'quill';
import BlotFormatter from 'quill-blot-formatter';
import 'quill/dist/quill.snow.css';
import { addQuillTitle } from '../../utils/index';
/* 图片缩放插件 */
Quill.register('modules/blotFormatter', BlotFormatter);
/* Quill内置的模块只能通过Quill.import函数导入 */
const Image = Quill.import('formats/image');
Image.className = 'img-fluid';
Quill.register(Image, true);
/* 对Link插入链接功能进行自定义 */
// 原生的Quill必须插入**完整**的URL
const Link = Quill.import('formats/link');
Link.sanitize = function(url: string | undefined) {
  if (!url) return '';
  if (_.startsWith(url, 'http://') || _.startsWith(url, 'https://')) {
    return url;
  }
  return `https://${url}`;
};

@Component({})
export default class App extends Vue {
  // 默认编辑区域显示的内容
  @Prop({ default: '' }) readonly defaultText!: string;
  // 知识点！后面讲
  @Ref('editor') readonly quillDom!: HTMLElement;

  quill: any = null;
  // 配置toolbar，需要哪些就添加那些
  toolbarOptions = [
    [{ header: [false, 1, 2, 3, 4] }],
    ['bold', 'italic', 'underline', 'strike'],
    [{ indent: '-1' }, { indent: '+1' }],
    [{ align: '' }, { align: 'center' }, { align: 'right' }, { align: 'justify' }],
    ['link', 'image', 'video'],
  ];

  options: QuillOptionsStatic = {
    bounds: this.quillDom,
    debug: false,
    // 主题
    theme: 'snow',
    modules: {
      // 工具栏  默认支持图片拖拽imageDrop
      toolbar: {
        container: this.toolbarOptions,
        handlers: {
          video: this.imageHandler,// 这里把video做成了图片上传，一般来说应该放到下面image中做个组件，让用户点击可以选择不同的图片源
          image: this.imageUpload,
          // link: this.handleLink,
        },
      },
      // 图片缩放 imageResize 现在用这个库，之前的image-resize已经不维护了，而且用起来各种报错不好解决
      blotFormatter: {},
      // 配置回退功能 Ctrl/command+Z
      history: {
        // Enable with custom configurations
        delay: 2000,
        userOnly: true,
        maxStack: 20,
      },
    },
    placeholder: '请输入研究分析',
  };

  /* 插入图片链接 */
  imageHandler() {
    const range = this.quill.getSelection();
    this.$prompt('请输入要插入的图片链接')
      .then((res: TODO) => {
        const { value } = res;
        if (isUrl(value) && this.isImage(value)) {
          // eslint-disable-next-line
          this.quill.insertEmbed(range.index, 'image', value);
        } else {
          this.$message({ showClose: true, message: '请输入正确的图片链接', type: 'error' });
        }
      })
      .catch((e) => {
        console.error(e);
      });
  }

  // emit一个事件，把编辑区的内容传给父组件
  @Emit('rich-text')
  richText(text: string) {
    return text;
  }

  // 失去焦点，把编辑区的内容传给父组件 
  onEditorBlur() {
    this.richText(this.state.xx);
  }

  // watch，用于重新编辑内容
  @Watch('defaultText', { immediate: false, deep: false })
  onDefaultTextChange(newVal: string) {
    if (newVal !== '') {
      this.state.xx = newVal;
      this.richText(newVal);
    }
    /* 新的Quill编辑器都用delta格式存取内容 */
    if (typeof newVal === 'string') {
      this.quill.setContents(JSON.parse(this.defaultText));
    }
  }

  mounted() {
    // 知识点，此处DOM获取要用refs，不能使用document.getElementById等
    const dom = this.quillDom;
    this.options.bounds = dom;
    this.quill = new Quill(dom, this.options);
    if (this.defaultText) {
      try {
        // 判断一下内容是不是JSON（Delta）格式的
        if (this.defaultText.startsWith('{')) {
          this.quill.setContents(JSON.parse(this.defaultText));
        } else if (this.defaultText.startsWith('<')) {
          /* 知识点，处理HTML类型的内容 */
          const delta = this.quill.clipboard.convert(this.defaultText);
          this.quill.setContents(delta, 'silent');
        }
      } catch (e) {
        console.log(e);
      }
    }
    this.quill.on('text-change', () => {
      this.richText(this.quill.getContents());
    });
    /* 增加tip提示*/
    addQuillTitle();
    /* 修改添加链接时的输入框提示文字 */
    const linkInput = document.querySelector('input[data-link]');
    if (linkInput) {
      linkInput.setAttribute('data-link', '请输入链接 http(s)://...');
    }
  }

  /* 组件销毁前清除历史缓存 */
  beforeDestroy() {
    this.quill.history.clear();
  }







```