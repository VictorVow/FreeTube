<template>
  <FtCard class="watchVideoInfo">
    <div>
      <h1
        class="videoTitle"
        dir="auto"
      >
        {{ title }}
      </h1>
      <div
        v-if="isUnlisted || showAiBadge"
        class="videoBadges"
      >
        <div
          v-if="isUnlisted"
          class="unlistedBadge"
        >
          {{ t('Video.Unlisted') }}
        </div>
        <div
          v-if="showAiBadge"
          class="aiBadge"
          :title="t('Video.AI: Content was made with AI')"
          :aria-label="t('Video.AI: Content was made with AI')"
        >
          <FontAwesomeIcon :icon="['fas', 'circle-info']" />
          <span>{{ t('Video.AI') }}</span>
        </div>
      </div>
    </div>
    <div class="videoMetrics">
      <div class="datePublishedAndViewCount">
        {{ publishedString }} {{ dateString }}
        <template
          v-if="!hideVideoViews"
        >
          <span class="seperator">• </span><span class="videoViews">{{ parsedViewCount }}</span>
        </template>
      </div>
      <div
        v-if="!hideVideoLikesAndDislikes"
        class="likeBarContainer"
      >
        <div
          class="likeSection"
        >
          <span class="likeCount"><FontAwesomeIcon :icon="['fas', 'thumbs-up']" /> {{ parsedLikeCount }}</span>
        </div>
      </div>
    </div>
    <div class="videoButtons">
      <div
        class="profileRow"
      >
        <div
          v-if="!hideUploader"
        >
          <component
            :is="enableChannelLinks ? 'RouterLink' : 'div'"
            :to="`/channel/${channelId}`"
          >
            <img
              :src="channelThumbnail"
              :class="enableChannelLinks ? '' : 'initialCursor'"
              class="channelThumbnail"
              alt=""
            >
          </component>
        </div>
        <div>
          <div
            v-if="!hideUploader"
          >
            <component
              :is="enableChannelLinks ? 'RouterLink' : 'span'"
              :to="`/channel/${channelId}`"
              :class="enableChannelLinks ? '' : 'initialCursor'"
              class="channelName"
              dir="auto"
            >
              {{ channelName }}
            </component>
          </div>
          <FtSubscribeButton
            v-if="!hideUnsubscribeButton"
            :channel-id="channelId"
            :channel-name="channelName"
            :channel-thumbnail="channelThumbnail"
            :subscription-count-text="subscriptionCountText"
          />
        </div>
      </div>
      <div class="videoOptions">
        <span class="videoOptionsMobileRow">
          <FtIconButton
            v-if="showPlaylists && !isUpcoming"
            :title="t('User Playlists.Add to Playlist')"
            :icon="['fas', 'plus']"
            theme="base"
            @click="togglePlaylistPrompt"
          />
          <FtIconButton
            v-if="firstNonQuickBookmarkPlaylistContainingVideo"
            :title="t('User Playlists.Remove from Named Playlist', { playlistName: firstNonQuickBookmarkPlaylistContainingVideo.playlistName })"
            :icon="['fas', 'bookmark']"
            theme="base favorite"
            @click="removeFromNonQuickBookmarkPlaylist"
          />
          <FtIconButton
            v-if="isQuickBookmarkEnabled"
            :title="quickBookmarkIconText"
            :icon="isInQuickBookmarkPlaylist ? ['fas', 'heart'] : ['far', 'heart']"
            class="quickBookmarkVideoIcon"
            :class="{
              bookmarked: isInQuickBookmarkPlaylist,
            }"
            :theme="quickBookmarkIconTheme"
            @click="toggleQuickBookmarked"
          />
          <FtIconButton
            v-if="canSaveWatchedProgress && watchedProgressSavingInSemiAutoMode"
            :title="t('Video.Save Watched Progress')"
            :icon="['fas', 'bars-progress']"
            @click="saveWatchedProgressManually"
          />
        </span>
        <span class="videoOptionsMobileRow">
          <FtIconButton
            v-if="!isUpcoming"
            :title="t('Change Format.Change Media Formats')"
            theme="secondary"
            :icon="['fas', 'file-video']"
            :dropdown-options="formatTypeOptions"
            @click="changeFormat"
          />
          <FtIconButton
            v-if="USING_ELECTRON"
            class="proxyButton"
            :class="{ inactive: proxyMode === 'off', nym: proxyMode === 'nym', reconnecting: reconnectingNym }"
            :title="proxyButtonTitle"
            :icon="['fas', reconnectingNym ? 'rotate' : 'network-wired']"
            :theme="useProxy ? 'primary' : 'secondary'"
            @click="cycleProxy"
            @contextmenu="reconnectNym"
          />
          <FtIconButton
            v-if="USING_ELECTRON"
            class="accountCookiesButton"
            :class="{ inactive: !useAccountCookies }"
            :title="accountCookiesButtonTitle"
            :icon="['fas', 'cookie-bite']"
            :theme="useAccountCookies ? 'primary' : 'secondary'"
            @click="toggleAccountCookies"
          />
          <FtIconButton
            class="swapSectionsButton"
            :class="{ inactive: !swapWatchPageSections }"
            :title="t('Video.Swap Watch Page Sections')"
            :icon="['fas', 'exchange-alt']"
            theme="secondary"
            @click="toggleSwapWatchPageSections"
          />
          <FtIconButton
            v-if="USING_ELECTRON && externalPlayer !== ''"
            :title="t('Video.External Player.OpenInTemplate', { externalPlayer })"
            :icon="['fas', 'external-link-alt']"
            theme="secondary"
            @click="handleExternalPlayer"
          />
          <FtIconButton
            :title="t('Video.Reload Page')"
            :icon="['fas', 'rotate-right']"
            theme="secondary"
            @click="reloadPlayer"
          />
          <FtShareButton
            v-if="!hideSharingActions"
            :id="id"
            :get-timestamp="getTimestamp"
            :playlist-id="playlistId"
          />
        </span>
      </div>
    </div>
  </FtCard>
</template>

<script setup>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { computed, onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'

import FtCard from '../ft-card/ft-card.vue'
import FtIconButton from '../FtIconButton/FtIconButton.vue'
import FtShareButton from '../FtShareButton/FtShareButton.vue'
import FtSubscribeButton from '../FtSubscribeButton/FtSubscribeButton.vue'

import store from '../../store'

import { debounce, formatNumber, showToast, getLocalesWithFallback } from '../../helpers/utils'
import { clearAccountCookies, refreshAccountCookies } from '../../helpers/api/local'

const props = defineProps({
  id: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  channelId: {
    type: String,
    required: true
  },
  channelName: {
    type: String,
    required: true
  },
  channelThumbnail: {
    type: String,
    required: true
  },
  published: {
    type: Number,
    required: true
  },
  premiereDate: {
    type: Date,
    default: undefined
  },
  viewCount: {
    type: Number,
    default: null
  },
  subscriptionCountText: {
    type: String,
    required: true
  },
  likeCount: {
    type: Number,
    default: 0
  },
  dislikeCount: {
    type: Number,
    default: 0
  },
  getTimestamp: {
    type: Function,
    required: true
  },
  isLive: {
    type: Boolean,
    required: false
  },
  isLiveContent: {
    type: Boolean,
    required: true
  },
  isUpcoming: {
    type: Boolean,
    required: true
  },
  playlistId: {
    type: String,
    default: null
  },
  /** @type {import('vue').PropType<() => { index: number, reverse: boolean, shuffle: boolean, loop: boolean }>} */
  getPlaylistState: {
    type: Function,
    required: true
  },
  lengthSeconds: {
    type: Number,
    required: true
  },
  videoThumbnail: {
    type: String,
    required: true
  },
  inUserPlaylist: {
    type: Boolean,
    required: true
  },
  isUnlisted: {
    type: Boolean,
    required: false
  },
  contentDisclosures: {
    type: Array,
    default: null
  },
  canSaveWatchedProgress: {
    type: Boolean,
    required: true
  },
})

const emit = defineEmits([
  'change-format',
  'pause-player',
  'save-watched-progress',
  'reload-player',
])

const USING_ELECTRON = process.env.IS_ELECTRON

const { locale, t } = useI18n()

const showAiBadge = computed(() => {
  const LABEL_REGEX = /\b(ai|artificial intelligence|altered|synthetic)\b/i

  return props.contentDisclosures?.some(item => LABEL_REGEX.test(item.label)) || false
})

/** @type {import('vue').ComputedRef<boolean>} */
const hideSharingActions = computed(() => store.getters.getHideSharingActions)

/** @type {import('vue').ComputedRef<boolean>} */
const hideUnsubscribeButton = computed(() => store.getters.getHideUnsubscribeButton)

/** @type {import('vue').ComputedRef<boolean>} */
const hideUploader = computed(() => store.getters.getHideUploader)

/** @type {import('vue').ComputedRef<boolean>} */
const hideVideoLikesAndDislikes = computed(() => store.getters.getHideVideoLikesAndDislikes)

const parsedLikeCount = computed(() => {
  if (hideVideoLikesAndDislikes.value || props.likeCount === null) {
    return null
  }

  return formatNumber(props.likeCount)
})

/** @type {import('vue').ComputedRef<boolean>} */
const hideVideoViews = computed(() => store.getters.getHideVideoViews)

const parsedViewCount = computed(() => {
  if (hideVideoViews.value || props.viewCount == null) {
    return null
  }

  return t('Global.Counts.View Count', { count: formatNumber(props.viewCount) }, props.viewCount)
})

const dateString = computed(() => {
  const locales = getLocalesWithFallback(locale.value)
  const formatter = new Intl.DateTimeFormat(locales, { dateStyle: 'medium' })
  const localeDateString = formatter.format(props.published)
  // replace spaces with no break spaces to make the date act as a single entity while wrapping
  return localeDateString.replaceAll(' ', '\u00A0')
})

const publishedString = computed(() => {
  if (props.isLive) {
    return t('Video.Started streaming on')
  } else if (props.isLiveContent && !props.isLive) {
    return t('Video.Streamed on')
  } else {
    return t('Video.Published on')
  }
})

const formatTypeOptions = computed(() => [
  {
    label: t('Change Format.Use Dash Formats'),
    value: 'dash'
  },
  {
    label: t('Change Format.Use Legacy Formats'),
    value: 'legacy'
  },
  {
    label: t('Change Format.Use Audio Formats'),
    value: 'audio'
  }
])

/**
 * @param {'dash' | 'legacy' | 'audio'} value
 */
function changeFormat(value) {
  emit('change-format', value)
}

function reloadPlayer() {
  emit('reload-player')
}

const watchedProgressSavingInSemiAutoMode = computed(() => {
  return store.getters.getWatchedProgressSavingMode === 'semi-auto'
})

function saveWatchedProgressManually() {
  emit('save-watched-progress')
}

/** @type {import('vue').ComputedRef<boolean>} */
const rememberHistory = computed(() => store.getters.getRememberHistory)

const historyEntryExists = computed(() => store.getters.getHistoryCacheById[props.id] !== undefined)

/** @type {import('vue').ComputedRef<string>} */
const externalPlayer = computed(() => store.getters.getExternalPlayer)

/** @type {import('vue').ComputedRef<boolean>} */
const swapWatchPageSections = computed(() => store.getters.getSwapWatchPageSections)

function toggleSwapWatchPageSections() {
  store.dispatch('updateSwapWatchPageSections', !swapWatchPageSections.value)
}

/** @type {import('vue').ComputedRef<boolean>} */
const useProxy = computed(() => store.getters.getUseProxy)

// The proxies share a host (the one in Proxy Settings) and differ only by port
const TS_EXIT_PROXY_PORT = '8888'
const NYM_PROXY_PORT = '8889'

/** @type {import('vue').ComputedRef<'off' | 'ts-exit' | 'nym'>} */
const proxyMode = computed(() => {
  if (!useProxy.value) {
    return 'off'
  }

  return store.getters.getProxyPort === NYM_PROXY_PORT ? 'nym' : 'ts-exit'
})

const proxyButtonTitle = computed(() => {
  switch (proxyMode.value) {
    case 'nym':
      return t('Settings.Proxy Settings.Toggle NymVPN')
    case 'ts-exit':
      return t('Settings.Proxy Settings.Toggle ts-exit')
    default:
      return t('Settings.Proxy Settings.Toggle Off')
  }
})

/**
 * YouTube ties the streaming URLs to the IP address that requested them,
 * so the video has to be requested again after the route changes.
 * Debounced so that pressing the button twice to skip a state only reloads once.
 */
const reloadAfterRouteChange = debounce(() => {
  // A captcha on the old IP address says nothing about the new one, so try the watch page again
  sessionStorage.removeItem('playerHtmlHomepageFallback')
  reloadPlayer()
}, 1200)

/** Off -> ts-exit -> NymVPN -> Off */
async function cycleProxy() {
  const enable = proxyMode.value !== 'nym'
  const port = proxyMode.value === 'ts-exit' ? NYM_PROXY_PORT : TS_EXIT_PROXY_PORT

  store.dispatch('updateProxyPort', port)
  store.dispatch('updateUseProxy', enable)

  if (process.env.IS_ELECTRON) {
    if (enable) {
      await window.ftElectron.enableProxy(`${store.getters.getProxyProtocol}://${store.getters.getProxyHostname}:${port}`)
    } else {
      await window.ftElectron.disableProxy()
    }

    reloadAfterRouteChange()
  }
}

const reconnectingNym = ref(false)

/** Right click while on NymVPN: switch to another Nym gateway */
async function reconnectNym() {
  if (!process.env.IS_ELECTRON || proxyMode.value !== 'nym' || reconnectingNym.value) {
    return
  }

  reconnectingNym.value = true
  showToast(t('Settings.Proxy Settings.NymVPN Reconnecting'))

  try {
    if (await window.ftElectron.reconnectNym()) {
      showToast(t('Settings.Proxy Settings.NymVPN Reconnected'))

      // the route may have been changed while waiting
      if (proxyMode.value === 'nym') {
        reloadAfterRouteChange()
      }
    } else {
      showToast(t('Settings.Proxy Settings.NymVPN Reconnect Failed'))
    }
  } finally {
    reconnectingNym.value = false
  }
}

/** @type {import('vue').ComputedRef<boolean>} */
const useAccountCookies = computed(() => store.getters.getUseAccountCookies)

const accountCookiesButtonTitle = computed(() => {
  return useAccountCookies.value
    ? t('Settings.Account Cookies Settings.Toggle On')
    : t('Settings.Account Cookies Settings.Toggle Off')
})

async function toggleAccountCookies() {
  const enabled = !useAccountCookies.value
  store.dispatch('updateUseAccountCookies', enabled)

  try {
    if (enabled) {
      const result = await refreshAccountCookies({
        browser: store.getters.getAccountCookiesBrowser,
        profile: store.getters.getAccountCookiesProfile
      })

      if (result && result.count > 0) {
        showToast(result.hasAuth
          ? t('Settings.Account Cookies Settings.Cookies Imported', { count: result.count })
          : t('Settings.Account Cookies Settings.Not Signed In'))
      } else {
        showToast(t('Settings.Account Cookies Settings.No Cookies Found'))
      }
    } else {
      await clearAccountCookies()
      showToast(t('Settings.Account Cookies Settings.Disabled Toast'))
    }
  } catch (error) {
    console.error(error)
    showToast(t('Settings.Account Cookies Settings.Import Failed'))
  }
}

/** @type {import('vue').ComputedRef<number>} */
const defaultPlayback = computed(() => store.getters.getDefaultPlayback)

function handleExternalPlayer() {
  emit('pause-player')

  let payload

  // Only play video in non playlist mode when user playlist detected
  if (props.inUserPlaylist) {
    payload = {
      videoId: props.id,
      startTime: props.getTimestamp(),
      playbackRate: defaultPlayback.value,
    }
  } else {
    const playlistState = props.getPlaylistState()

    payload = {
      videoId: props.id,
      playlistId: props.playlistId,
      startTime: props.getTimestamp(),
      playbackRate: defaultPlayback.value,
      playlistIndex: playlistState.index,
      playlistReverse: playlistState.reverse,
      playlistShuffle: playlistState.shuffle,
      playlistLoop: playlistState.loop
    }
  }

  if (process.env.IS_ELECTRON) {
    window.ftElectron.openInExternalPlayer(payload)
  }

  if (rememberHistory.value) {
    // Marking as watched
    const videoData = {
      videoId: props.id,
      title: props.title,
      author: props.channelName,
      authorId: props.channelId,
      published: props.published,
      description: props.description,
      viewCount: props.viewCount,
      lengthSeconds: props.lengthSeconds,
      watchProgress: 0,
      timeWatched: Date.now(),
      isLive: false,
      type: 'video'
    }

    store.dispatch('updateHistory', videoData)

    if (!historyEntryExists.value) {
      showToast(t('Video.Video has been marked as watched'))
    }
  }
}

onMounted(() => {
  if (process.env.IS_ELECTRON || 'mediaSession' in navigator) {
    navigator.mediaSession.metadata = new MediaMetadata({
      title: props.title,
      artist: props.channelName,
      artwork: [{
        src: props.videoThumbnail,
        sizes: '128x128',
        type: 'img/png'
      }]
    })
  }
})

const showPlaylists = computed(() => !store.getters.getHidePlaylists)

function togglePlaylistPrompt() {
  const videoData = {
    videoId: props.id,
    title: props.title,
    author: props.channelName,
    authorId: props.channelId,
    description: props.description,
    viewCount: props.viewCount,
    lengthSeconds: props.lengthSeconds,
    published: props.published,
    premiereDate: props.premiereDate
  }

  store.dispatch('showAddToPlaylistPromptForManyVideos', { videos: [videoData] })
}

const quickBookmarkPlaylist = computed(() => store.getters.getQuickBookmarkPlaylist)

const isQuickBookmarkEnabled = computed(() => quickBookmarkPlaylist.value != null)

const firstNonQuickBookmarkPlaylistContainingVideo = computed(() => {
  const id = props.id
  const quickBookmarkId = quickBookmarkPlaylist.value?._id
  return store.getters.getAllPlaylists.find((playlist) => {
    if (playlist._id === quickBookmarkId) { return false }
    return playlist.videos.some((video) => video.videoId === id)
  }) ?? null
})

const isInQuickBookmarkPlaylist = computed(() => {
  if (!isQuickBookmarkEnabled.value) { return false }

  // Accessing a reactive property has a negligible amount of overhead,
  // however as we know that some users have playlists that have more than 10k items in them
  // it adds up quickly. So create a temporary variable outside of the array, so we only have to do it once.
  // Also the search is retriggered every time any playlist is modified.
  const id = props.id

  return quickBookmarkPlaylist.value.videos.some((video) => {
    return video.videoId === id
  })
})

const quickBookmarkIconText = computed(() => {
  if (!isQuickBookmarkEnabled.value) { return '' }

  const translationProperties = {
    playlistName: quickBookmarkPlaylist.value.playlistName,
  }
  return isInQuickBookmarkPlaylist.value
    ? t('User Playlists.Remove from Favorites', translationProperties)
    : t('User Playlists.Add to Favorites', translationProperties)
})

const quickBookmarkIconTheme = computed(() => isInQuickBookmarkPlaylist.value ? 'base favorite' : 'base')

function toggleQuickBookmarked() {
  if (!isQuickBookmarkEnabled.value) {
    // This should be prevented by UI
    return
  }

  if (isInQuickBookmarkPlaylist.value) {
    removeFromQuickBookmarkPlaylist()
  } else {
    addToQuickBookmarkPlaylist()
  }
}

function addToQuickBookmarkPlaylist() {
  const videoData = {
    videoId: props.id,
    title: props.title,
    author: props.channelName,
    authorId: props.channelId,
    lengthSeconds: props.lengthSeconds,
    published: props.published,
    premiereDate: props.premiereDate
  }

  store.dispatch('addVideo', {
    _id: quickBookmarkPlaylist.value._id,
    videoData,
  })

  // TODO: Maybe show playlist name
  showToast(t('Video.Video has been saved'))
}

function removeFromQuickBookmarkPlaylist() {
  store.dispatch('removeVideo', {
    _id: quickBookmarkPlaylist.value._id,
    // Remove all playlist items with same videoId
    videoId: props.id,
  })

  // TODO: Maybe show playlist name
  showToast(t('Video.Video has been removed from your saved list'))
}

const enableChannelLinks = computed(() => !store.getters.getDisableChannelLinks)

function removeFromNonQuickBookmarkPlaylist() {
  const playlist = firstNonQuickBookmarkPlaylistContainingVideo.value
  if (!playlist) { return }
  store.dispatch('removeVideo', {
    _id: playlist._id,
    videoId: props.id,
  })
  showToast(t('Video.Video has been removed from your saved list'))
}
</script>

<style scoped src="./WatchVideoInfo.css" />
