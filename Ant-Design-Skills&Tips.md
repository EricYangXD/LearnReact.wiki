# 重点记录一些antd组件库使用时遇到的问题以及解决方法

## Form组件

### 校验


`
const [form] = Form.useForm();
<Form
   {...LAYOUT}
   form={form}
   name="role"
   scrollToFirstError
>`