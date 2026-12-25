<template>
  <div class="footer">
    <div
      style="background-color:#383d61"
      class="footer--bg"
    />
    <div class="footer--inner">
      <div class="am-g">
        <div class="am-u-md-6 ">
          <div class="footer_main--column">
            <strong class="footer_main--column_title">{{ $t('message.downloadLink') }}</strong>
            <div class="footer_about">
              <p class="footer_about--text">
                {{ $t('message.refer') }} <a
                  href="https://github.com/rustsbi/rustsbi"
                  target="_blank"
                >https://github.com/rustsbi/rustsbi</a>
              </p>
            </div>
            <strong class="footer_main--column_title">{{ $t('message.basicInfo') }}</strong>
            <div class="footer_about">
              <p class="footer_about--text">
                {{ $t('message.refer') }} <a
                  href="https://docs.rs/rustsbi/latest/rustsbi"
                  target="_blank"
                >https://docs.rs/rustsbi/latest/rustsbi</a> 
              </p>
            </div>
          </div>
        </div>
        <div class="am-u-md-6 ">
          <div class="footer_main--column">
            <strong class="footer_main--column_title">{{ $t('message.contactDetails') }}</strong>
            <ul class="footer_contact_info">
              <li class="footer_contact_info--item">
                <i
                  class="am-icon-mail-forward"
                /><span v-html="$t('message.contactEmail')"></span>
              </li>
              <li class="footer_contact_info--item">
                <i
                  class="am-icon-map-marker"
                /><span>{{ $t('message.contactAddress') }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
      <div class="am-text-center am-padding-bottom">
        <a
          class="footer_navigation--link"
          href="https://beian.miit.gov.cn/"
          target="_blank"
          rel="noopener noreferrer"
        >京ICP备2026093432号</a>
      </div>
    </div>
  </div>
</template>

<script>
export default {
	name: "Footer"
}
</script>

<style scoped>

</style>
