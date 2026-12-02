<template>
  <div class="d-flex flex-wrap align-items-center mt-2">
    <button
      type="button"
      class="btn btn-sm btn-outline-primary mr-2 mb-1"
      :disabled="!query || saving"
      @click="saveCurrent"
    >
      {{ $i18n('wikisearch-saved-queries-save').text() }}
    </button>
    <a
      :href="historyUrl"
      class="btn btn-sm btn-link mb-1"
    >
      {{ $i18n('wikisearchsavedsearches').text() }}
    </a>
  </div>
</template>

<script>
/* global mw */

export default {
  name: 'SavedSearchActions',
  props: {
    historyUrl: {
      type: String,
      required: true,
    },
  },
  data() {
    return {
      query: null,
      saving: false,
      timer: null,
      lastRecorded: null,
    };
  },
  mounted() {
    mw.hook('wikisearchfrontent-pre-api-call').add(this.capture);
  },
  beforeDestroy() {
    clearTimeout(this.timer);
    mw.hook('wikisearchfrontent-pre-api-call').remove(this.capture);
  },
  methods: {
    capture(params) {
      if (params.meta !== 'WikiSearch') {
        return;
      }

      const url = new URLSearchParams(window.location.search);
      const filter = params.filter || '[]';
      const term = (params.term || '').trim();
      this.query = term || filter !== '[]' ? {
        pageid: params.pageid,
        term,
        filter,
        displayterm: url.get('term') || term,
        urlfilters: url.get('filters') || '',
      } : null;

      clearTimeout(this.timer);
      if (this.query && !Number(params.from)) {
        const { query } = this;
        const key = JSON.stringify(query);
        this.timer = setTimeout(() => {
          if (key !== this.lastRecorded) {
            this.save(query, false).done(() => { this.lastRecorded = key; });
          }
        }, 600);
      }
    },
    save(query, pinned) {
      return new mw.Api().postWithToken('csrf', {
        ...query,
        action: 'wikisearchsavequery',
        formatversion: 2,
        saved: pinned ? 1 : 0,
      });
    },
    saveCurrent() {
      this.saving = true;
      this.save(this.query, true).then(() => {
        mw.notify(this.$i18n('wikisearch-saved-queries-confirm').text(), { type: 'success' });
      }, () => {
        mw.notify(this.$i18n('wikisearch-saved-queries-error').text(), { type: 'error' });
      }).always(() => {
        this.saving = false;
      });
    },
  },
};
</script>
