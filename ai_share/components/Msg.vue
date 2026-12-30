<script setup>
import {onMounted, ref} from "vue";

const msg = ref('')
const show = ref(false)

const delay = (ms) => {
  return new Promise(resolve => {
    setTimeout(resolve, ms)
  })
}

const delayTextToHtml = async () => {
  let str = `AI的到来使得一些复杂或简单的页面变的比较容易去写，但是在它生成出来这些代码的时候，我们一定要去
  看下，毕竟我们才是最后出了问题来加班的人`
  for (let i = 0; i < str.length; i++) {
    msg.value += str[i]
    await delay(10)
  }
  msg.value = msg.value.replace(/加班/g, '<span  color-red text-xm font-bold>加班</span>')

  show.value = true
}

onMounted(() => {
  delayTextToHtml()
})

</script>



<template>
  <div class="msg_wrap" v-html="msg">
  </div>

  <div text-center mt-5 text-xm v-if="show">
    感谢大家观看

    <br />
  </div>

  <footer class="footer" v-if="show">
    Power by <a href="https://cn.sli.dev/" target="_blank">Slidev</a>
  </footer>
</template>


<style scoped lang="scss">
@keyframes blink {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}
.msg_wrap {
  color: #999;
  &:after {
    position: relative;
    top: 2px;
    content: '';
    margin-left: 5px;
    width: 3px;
    height: 16px;
    display: inline-block;
    background-color: #999999;
    animation: blink .3s linear infinite;
  }
}

.footer {
  position: absolute;
  bottom: 35px;
  left: 50%;
  color: #999;
  transform: translateX(-50%);
}
</style>
