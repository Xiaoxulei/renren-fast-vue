<template>
  <div class="my-component">
    <h2>{{ title }}</h2>
    <p>{{ description }}</p>
    <el-tree :data="menus" :props="defaultProps" :expand-on-click-node="false" show-checkbox node-key="catId"
      :default-expanded-keys="expandedKeys">
      <span class="custom-tree-node" slot-scope="{ node, data }">
        <span>{{ node.label }}</span>
        <span>
          <el-button v-if="node.level <= 2" type="text" size="mini" @click="() => append(data)">
            Append
          </el-button>
          <el-button type="text" size="mini" @click="edit(data)">
            edit
          </el-button>
          <el-button v-if="node.childNodes.length == 0" type="text" size="mini" @click="() => remove(node, data)">
            Delete
          </el-button>
        </span>
      </span>
    </el-tree>
    <el-dialog title="提示" :visible.sync="dialogVisible" width="30%">
      <el-form :model="category">
        <el-form-item label="分类名称" label-width="80px">
          <el-input v-model="category.name" autocomplete="off"></el-input>
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="dialogVisible = false">取 消</el-button>
        <el-button type="primary" @click="addCategory">确 定</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>

export default {
  name: 'MyComponent',
  props: {
    title: { type: String, default: '分类维护' },
    description: { type: String, default: '进行分类维护' }
  },
  data() {
    return {
      category:{name: "",parentCid:0,catLevel:1,showStatus:1,sort:0,catId: null},
      menus: [], // 响应式数据
      expandedKeys: [], // 存放默认展开的节点 id
      dialogVisible: false,
      defaultProps: {
        children: 'children', label: 'name'
      }
    }
  },
  methods: {
    addCategory() {
      if (!this.category.name) {
        this.$message({
          message: '分类名称不能为空',
          type: 'warning'
        });
        return;
      }
      this.$http({
        url: this.$http.adornUrl('/product/category/save'),
        method: 'post',
        data: this.$http.adornData(this.category,false)
      }).then(({ data }) => {
        this.$message({
          message: '分类添加成功',
          type: 'success'
        });
        this.dialogVisible = false;
        //刷新出新菜单
        this.getMenuList();
        this.expandedKeys = [this.category.parentCid];
      }).catch(err => {
        console.error("添加分类失败", err);
      });
    },
    edit(data) {
      this.dialogVisible = true;
      this.category.name = data.name;
      this.category.catId = data.catId;
      console.log("edit", this.category);
    },
    getMenuList() {
      this.$http({
        url: this.$http.adornUrl('/product/category/list/tree'),
        method: 'get'
      }).then(({ data }) => {
        console.log("成功获取到菜单数据", data.data);
        this.menus = data.data || [];
      }).catch(err => {
        console.error("获取菜单数据失败", err);
      });
    },
    append(data) {
      console.log("apend", data);
      this.dialogVisible = true;
      this.category.parentCid = data.catId;
      this.catLevel = data.catLevel*1 + 1;
      console.log("apend", this.category);
    },

    remove(node, data) {
      var ids = [data.catId];
      this.$confirm(`是否删除【${data.name}】菜单?`, '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.$http({
          url: this.$http.adornUrl('/product/category/delete'),
          method: 'post',
          data: this.$http.adornData(ids, false)
        }).then(({ data }) => {
          this.$message({
            message: '菜单删除成功',
            type: 'success'
          });
          //刷新出新菜单
          this.getMenuList();
          //设置需要默认展开的菜单
          this.expandedKeys = [node.parent.data.catId];
        });
      }).catch(() => {
        console.log("取消删除>>>>");
      });
    }
  },
  created() {
    this.getMenuList();
  }
}
</script>


<style scoped>
/* style 部分：组件局部样式，scoped 避免污染全局 */
.my-component {
  padding: 12px;
  border: 1px solid #eee;
  border-radius: 6px;
}

.my-component h2 {
  color: #42b983;
}

.my-component button {
  margin-top: 10px;
  padding: 6px 12px;
  border: none;
  background-color: #42b983;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

/* hover 状态 */
.my-component button:hover {
  background-color: #369870;
}
</style>
