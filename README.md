# 实验三 Android 界面组件

移动软件开发课程实验，作者：王鑫懿（学号 121052024077，软工三班）。

工程名 ComponentLab，主界面五个按钮进入五个独立界面，分别练习列表、对话框、菜单、上下文操作模式和 RecyclerView，互不影响，方便单独调试。

## 如何运行

1. 用 Android Studio 打开本目录（不要打开上层文件夹）
2. 首次 Sync 需要联网下载 Gradle 8.7 与依赖；国内网络若拉不动 Google Maven，可保留 `settings.gradle` 里的阿里云镜像
3. 选择模拟器或真机，运行 `app`

环境配置：Android Gradle Plugin 8.5.2 / Gradle 8.7 / compileSdk 34 / minSdk 24 / appcompat 1.6.1 / recyclerview 1.3.2 / Java。

---

## 实验报告

### 一、实验目的

实验二解决的是“控件怎么摆”，这次要解决的是“控件怎么用”。做完之后应该能独立处理列表、对话框、菜单和复杂列表这几类界面：

1. 掌握 ListView 配合 SimpleAdapter 显示带图文的列表，并处理点击事件；
2. 会用自定义布局的 AlertDialog，理解 `setView` 的作用；
3. 会用 XML 定义菜单和子菜单，并在代码里响应菜单项；
4. 理解上下文操作模式（ActionMode），能做多选删除；
5. 掌握 RecyclerView 的 Adapter 与 ViewHolder 写法，能局部刷新列表；
6. 会用 Toast 和 Notification 给用户反馈。

### 二、实验环境

| 项目 | 配置 |
| --- | --- |
| 开发工具 | Android Studio 2026.1.4（Quail 4） |
| 构建工具 | Gradle 8.7，Android Gradle Plugin 8.5.2 |
| 编译 / 目标 SDK | compileSdk 34，targetSdk 34 |
| 最低 SDK | minSdk 24（Android 7.0） |
| 依赖库 | appcompat 1.6.1，recyclerview 1.3.2 |
| 运行设备 | 模拟器 Android 14（API 34） |
| 图片资源 | 课程群文件 实验3图片.zip 中的 6 张动物图片 |

### 三、实现说明与关键代码

#### 1. ListView + SimpleAdapter

六张动物图片复制到 `res/drawable-nodpi` 目录，避免被按密度缩放。列表项布局 `item_animal.xml` 水平排列 TextView 加 ImageView，名称占剩余宽度，图片固定 48dp。数据用 `List<Map<String, Object>>` 组织，每个 Map 放 `name` 和 `icon` 两个键，SimpleAdapter 再把这两个键映射到布局里的两个控件。

```java
List<Map<String, Object>> data = new ArrayList<>();
for (int i = 0; i < names.length; i++) {
    Map<String, Object> item = new HashMap<>();
    item.put("name", names[i]);
    item.put("icon", images[i]);          // 注意是资源 id，不是图片对象
    data.add(item);
}
SimpleAdapter adapter = new SimpleAdapter(this, data, R.layout.item_animal,
        new String[]{"name", "icon"}, new int[]{R.id.tv_name, R.id.iv_icon});
listView.setAdapter(adapter);
listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        Map<String, Object> item = (Map<String, Object>) parent.getItemAtPosition(position);
        String name = String.valueOf(item.get("name"));
        Toast.makeText(ListViewActivity.this, "你选中了：" + name, Toast.LENGTH_SHORT).show();
        showNotification(name);
    }
});
```

发送通知时先创建渠道，再用 NotificationCompat 构造通知，smallIcon 用 `R.mipmap.ic_launcher`，contentTitle 用被点击的名称。Android 13 以上先检查权限，没有权限就发起申请，授权回调里再补发。

#### 2. 自定义布局的 AlertDialog

对话框布局单独写在 `dialog_custom.xml` 里：顶部橙色背景 TextView 当标题栏，中间两个 EditText，底部一条分割线加两个按钮。代码里用 LayoutInflater 加载这个布局，再调用 Builder 的 `setView` 把它塞进对话框。按钮的点击事件直接在加载出来的布局上查找并绑定，Cancel 关闭对话框，Sign in 先校验输入是否为空。

```java
View content = getLayoutInflater().inflate(R.layout.dialog_custom, null);
AlertDialog.Builder builder = new AlertDialog.Builder(this);
builder.setView(content);                 // 关键：把自定义布局交给对话框
final AlertDialog dialog = builder.create();

final EditText etUsername = content.findViewById(R.id.et_username);
Button cancel = content.findViewById(R.id.btn_cancel);
Button signIn = content.findViewById(R.id.btn_sign_in);

cancel.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        dialog.dismiss();
    }
});
signIn.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        String username = etUsername.getText().toString().trim();
        if (TextUtils.isEmpty(username)) {
            Toast.makeText(DialogActivity.this, "用户名不能为空",
                    Toast.LENGTH_SHORT).show();
            return;
        }
        Toast.makeText(DialogActivity.this, "欢迎你，" + username,
                Toast.LENGTH_SHORT).show();
        dialog.dismiss();
    }
});
dialog.show();
```

#### 3. XML 定义菜单

菜单资源 `menu_main.xml` 中，“字体大小”和“字体颜色”都是带子菜单的 item，子菜单里再列具体选项；“普通菜单项”是不带子菜单的普通条目。代码里在 `onCreateOptionsMenu` 中 inflate，在 `onOptionsItemSelected` 中按 id 分发处理：字号用 `setTextSize` 设成 10、16、20sp，颜色用 `setTextColor` 设成红色或黑色，普通菜单项只弹 Toast。

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.menu_main, menu);
    return true;
}

@Override
public boolean onOptionsItemSelected(MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.font_small) {
        tvTest.setTextSize(TypedValue.COMPLEX_UNIT_SP, 10);
        return true;
    } else if (id == R.id.font_large) {
        tvTest.setTextSize(TypedValue.COMPLEX_UNIT_SP, 20);
        return true;
    } else if (id == R.id.color_red) {
        tvTest.setTextColor(0xFFD32F2F);
        return true;
    } else if (id == R.id.action_normal) {
        Toast.makeText(this, "点击了普通菜单项", Toast.LENGTH_SHORT).show();
        return true;
    }
    return super.onOptionsItemSelected(item);
}
```

#### 4. ActionMode 上下文菜单

ListView 的 `choiceMode` 设为 `CHOICE_MODE_MULTIPLE_MODAL`，再设置 MultiChoiceModeListener。长按后系统自动进入 ActionMode，`onCreateActionMode` 里加载带删除图标的菜单，`onItemCheckedStateChanged` 里把标题改成“选中数量 + selected”，`onActionItemClicked` 里倒序遍历删除选中项并调用 `notifyDataSetChanged`，最后调用 `mode.finish()` 退出。

```java
listView.setChoiceMode(ListView.CHOICE_MODE_MULTIPLE_MODAL);
listView.setMultiChoiceModeListener(new AbsListView.MultiChoiceModeListener() {
    public void onItemCheckedStateChanged(ActionMode mode, int position, long id, boolean checked) {
        mode.setTitle(getCheckedCount(listView) + " selected");
    }
    public boolean onCreateActionMode(ActionMode mode, Menu menu) {
        mode.getMenuInflater().inflate(R.menu.menu_action_mode, menu);
        return true;
    }
    public boolean onActionItemClicked(ActionMode mode, MenuItem item) {
        if (item.getItemId() == R.id.action_delete) {
            for (int i = data.size() - 1; i >= 0; i--) {
                if (listView.getCheckedItemPositions().get(i)) {
                    data.remove(i);
                }
            }
            adapter.notifyDataSetChanged();
            mode.finish();
            return true;
        }
        return false;
    }
    public void onDestroyActionMode(ActionMode mode) { listView.clearChoices(); }
    public boolean onPrepareActionMode(ActionMode mode, Menu menu) { return false; }
});
```

#### 5. RecyclerView

RecyclerView 必须手动设置 LayoutManager，否则什么都不显示。Adapter 继承 RecyclerView.Adapter，在 `onCreateViewHolder` 中 inflate 列表项布局，在 `onBindViewHolder` 中设置名称、图片和点击事件。新增记录时不刷新整个列表，只用 `notifyItemInserted` 通知插入位置，再 `scrollToPosition` 滚到新增项。

```java
@Override
public void onBindViewHolder(ViewHolder holder, int position) {
    final Animal animal = data.get(position);
    holder.name.setText(animal.name);
    holder.icon.setImageResource(animal.imageRes);
    holder.itemView.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View v) {
            Toast.makeText(RecyclerViewActivity.this, animal.name,
                    Toast.LENGTH_SHORT).show();
        }
    });
}

// 新增一条记录后局部刷新
animals.add(new Animal("新增动物 " + count, R.drawable.cat));
adapter.notifyItemInserted(animals.size() - 1);
recyclerView.scrollToPosition(animals.size() - 1);
```

### 四、运行结果

**图 1　ListView + SimpleAdapter 的动物列表**

![动物列表](docs/images/list.png)

六种动物按顺序显示，名称在左、缩略图在右，行与行之间有细分割线。

**图 2　点击列表项后弹出的 Toast 与通知**

![Toast 与通知](docs/images/toast_notify.png)

点击 Lion 时先弹出“你选中了：Lion”的 Toast，紧接着通知栏出现一条通知，图标是应用自己的图标，标题是 Lion，正文是“你刚刚在动物列表里点击了 Lion”。

**图 3　自定义布局的登录对话框**

![登录对话框](docs/images/dialog.png)

橙色标题栏、两个带下划线的输入框和底部的 Cancel、Sign in 分列两侧，整体比系统默认的对话框更接近登录页的样式。用户名留空点 Sign in 会提示“用户名不能为空”，填好再点则弹出欢迎信息并自动关闭。

**图 4　XML 菜单及子菜单效果**

![XML 菜单与子菜单](docs/images/menu.png)

右上角三个点展开后能看到“字体大小”“普通菜单项”“字体颜色”三项，其中“字体大小”和“字体颜色”两项带子菜单。选“大”之后测试文本明显变大，选“红色”后文字变红，选“普通菜单项”只弹 Toast，说明子菜单和普通菜单项的响应都对。

**图 5　ActionMode 多选状态栏**

![ActionMode 多选栏](docs/images/actionmode.png)

长按列表里的一项之后顶部出现深色的操作栏，标题显示“1 selected”，右侧是删除图标；继续勾选其他条目，标题会跟着变成“2 selected”“3 selected”，点删除图标就把选中的条目一次性移除，剩下的条目重新排列，不会留下空白行。

**图 6　RecyclerView 列表与新增记录**

![RecyclerView](docs/images/recycler.png)

六条记录显示正常；点列表项会弹出该动物的名称；点一次“添加一条记录”，列表末尾出现“新增动物 1”并自动滚到底部，往回滚动时图片和名称仍然对应，没有出现串图或错位，说明 ViewHolder 的复用是正常的。

### 五、遇到的问题与解决方法

1. **SimpleAdapter 的图片显示不出来。** 一开始把 Bitmap 对象放进 Map，运行时列表是空白的。SimpleAdapter 的 icon 键要求是图片资源 id，改成 `R.drawable.lion` 这类 int 值之后才正常。
2. **通知不显示。** Android 8.0 以上的模拟器上调用 notify 没有任何反应，Logcat 也没有报错。原因是缺少 NotificationChannel。补上渠道创建后通知才出现；后来又发现 Android 13 需要 POST_NOTIFICATIONS 权限，于是加了运行时申请。
3. **对话框内容被横向拉满、圆角被裁掉。** 自定义布局根节点没有限制宽度，setView 之后撑满了整个对话框。给根布局设置合适的宽度和内边距后正常。
4. **点删除后列表数据变少但界面没变。** 原因是只改了 List 没有调用 `notifyDataSetChanged`。加上之后列表刷新；后来做 RecyclerView 时改用 `notifyItemInserted`，动画更自然，也不用整页重绘。
5. **RecyclerView 一片空白。** 忘记设置 LayoutManager，只调用了 setAdapter。补上 LinearLayoutManager 之后才显示内容，这一点和 ListView 不同，需要特别注意。
6. **多选删除后位置错乱。** 一开始正序遍历删除，删掉前面的元素后后面的下标整体前移，导致少删或删错。改成倒序遍历后解决。

### 六、小结

这次实验把平时最常用的几类组件都过了一遍，最大的感受是它们都很依赖 Adapter 和事件回调。ListView 的 SimpleAdapter 写起来最快，但灵活性差；RecyclerView 代码多一些，可是 ViewHolder 把复用的逻辑摆到明面上，滚动时不再担心数据错位。自定义对话框这部分让我理解了 `setView` 的意义：系统对话框只是一个容器，里面的内容完全可以自己画。还有一个细节是版本兼容：同一个通知，在旧版本上直接就能弹，在新版本上要渠道、要权限，少了任何一步都静默失败，连报错都没有。

---

## 目录

```
app/src/main/java/        源码（五个界面 Activity）
app/src/main/res/         布局、菜单、drawable、字符串等资源
docs/images/              本报告引用的运行截图
docs/                     实验报告（Word 版本）
```
