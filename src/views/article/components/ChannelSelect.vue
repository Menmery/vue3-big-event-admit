<script setup>
import { ref } from 'vue'
import { artGetChannelsService } from '@/api/article'

// 接受父传来的数据
defineProps({
  modelValue: {
    type: [Number, String]
  }
})

// 发送给父的数据 (cateId接收)
const emit = defineEmits(['update:modelValue'])

const channelList = ref([])
const getChannelList = async () => {
  const res = await artGetChannelsService()
  channelList.value = res.data.data
  console.log(channelList.value)
}

getChannelList()
</script>

<template>
  <!-- vue3中 v-model => :modelValue 和 @update:modelValue -->
  <el-select :modelValue="modelValue" @update:modelValue="emit('update:modelValue', $event)">
    <!-- label => 展示给用户  value => 提交给后台 -->
    <el-option v-for="channel in channelList" :key="channel.id" :label="channel.cate_name"
      :value="channel.id"></el-option>
  </el-select>
</template>