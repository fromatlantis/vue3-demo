<template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png">
<el-button type="primary">搜索</el-button>
<el-button size="large" @click="add">大型按钮</el-button>
  <el-button size="mini">超小按钮</el-button>
  <ar-segmented
    :key="segmented.length"
                size="default"
                v-model="input"
                :options.prop="segmented"
                block="false"
            ></ar-segmented>
            <ar-input v-model="input"  :options="options"></ar-input>
            <el-switch v-model="switch2" disabled   inline-prompt
    active-text="是"
    inactive-text="否"></el-switch>
  <el-radio-group v-model="radio1" disabled>
      <el-radio value="1" size="large">Option 1</el-radio>
      <el-radio value="2" size="large">Option 2</el-radio>
  </el-radio-group>
  <el-checkbox v-model="checked1" disabled>Disabled</el-checkbox>
  <el-space >
  <el-input v-model="input" disabled>
    <template #prefix>123123123123</template>
  </el-input>
  <el-input size="large" v-model="input"></el-input>
  <el-input size="mini" v-model="input"></el-input>
  <el-input v-model="input" type="textarea" size="large"></el-input>
</el-space>
  <el-select v-model="value1" multiple placeholder="请选择">
    <el-option
      v-for="item in options"
      :key="item.value"
      :label="item.label"
      :value="item.value">
    </el-option>
  </el-select>
  <el-date-picker
      v-model="value1"
      type="date"
      placeholder="选择日期">
    </el-date-picker>
    <el-input-number v-model="num" :min="1" :max="10" label="描述文字"></el-input-number>
    <!-- <el-pagination
    background
      :current-page="num"
      :page-sizes="[100, 200, 300, 400]"
      :page-size="100"
      layout="total, sizes, prev, pager, next, jumper"
      :total="400">
    </el-pagination> -->
    <el-pagination background layout="prev, pager, next" :total="1000" />
<el-table
    :data="tableData"
    stripe
    style="width: 100%">
    <el-table-column
      prop="date"
      label="日期"
      width="180">
    </el-table-column>
    <el-table-column
      prop="name"
      label="姓名"
      width="180">
    </el-table-column>
    <el-table-column
      prop="address"
      label="地址">
    </el-table-column>
    <el-table-column
      label="操作">
      <template #default>
        <el-button type="text">编辑</el-button>
      </template>
    </el-table-column>
  </el-table>
  </div>
</template>

<script>
// import HelloWorld from './components/HelloWorld.vue'

export default {
  name: 'App',
  components: {
   
  },
  data() {
      return {
        checked1: false,
        switch2: true,
        num: 1,
        radio1: '1',
        input: '事件中心日志',
        segmented: ['事件中心日志', '中台组件日志'],
        tableData: [],
        value1: '',
        options: [{
          value: '选项1',
          label: '黄金糕'
        }, {
          value: '选项2',
          label: '双皮奶'
        }, {
          value: '选项3',
          label: '蚵仔煎'
        }, {
          value: '选项4',
          label: '龙须面'
        }, {
          value: '选项5',
          label: '北京烤鸭'
        }],
      }
    },
  methods: {
    change(e) {
      console.log(e)
    },
    add() {
      this.segmented.push('new');
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
