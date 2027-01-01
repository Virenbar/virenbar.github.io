<template>
  <div>
    <div class="card text-center mx-auto" style="max-width: 40rem;">
      <Title>
        {{ $t("page.home") }}
      </Title>
      <div class="card-header">
        Hello World!
      </div>
      <div class="card-body">
        <p class="card-text">
          {{ $t("home.P1") }}
        </p>
        <p class="card-text">
          {{ $t("home.P2") }}
        </p>
        <p class="d-flex flex-wrap justify-content-center">
          <a class="m-2" href="https://github.com/virenbar" target="_blank" title="GitHub">
            <font-awesome-icon icon="fa-brands fa-github" size="2xl" />
          </a>
          <a class="m-2" href="https://steamcommunity.com/id/virenbar" target="_blank" title="Steam">
            <font-awesome-icon icon="fa-brands fa-steam" size="2xl" />
          </a>
          <a class="m-2" href="https://t.me/Virenbar" target="_blank" title="Telegram">
            <font-awesome-icon icon="fa-brands fa-telegram" size="2xl" />
          </a>
          <a class="m-2" href="https://vk.ru/virenbar" target="_blank" title="VK">
            <font-awesome-icon icon="fa-brands fa-vk" size="2xl" />
          </a>
          <!-- <a class="m-2" href="https://open.spotify.com/user/virenbar" target="_blank">
            <font-awesome-icon icon="fa-brands fa-spotify" size="2xl" /> Spotify идёт нахуй
          </a> -->
          <a class="m-2" href="https://music.yandex.ru/playlists/lk.34d4fb30-a727-43fa-9ffc-e6927e425333" target="_blank" title="Яндекс Музыка">
            <IconYM class="fa-2xl" /> <!-- Плейлист избранного, профиля пользователя больше нет -->
          </a>
          <a class="m-2" href="https://listenbrainz.org/user/Virenbar/" target="_blank" title="ListenBrainz">
            <IconLB class="fa-2xl" />
          </a>
          <a class="m-2" href="https://www.youtube.com/@VirenbarVideos" target="_blank" title="YouTube">
            <font-awesome-icon icon="fa-brands fa-youtube" size="2xl" />
          </a>
          <!-- <a class="m-2" data-bs-toggle="modal" data-bs-target="#discordModal">
            <font-awesome-icon icon="fa-brands fa-discord" size="2xl />
          </a> -->
        </p>
      </div>
    </div>
    <div id="discordModal" class="modal fade" tabindex="-1" aria-labelledby="discordModalLabel" aria-hidden="true">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h1 id="discordModalLabel" class="modal-title fs-5">
              Discord title
            </h1>
            sdasf
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close" />
          </div>
          <div class="modal-body">
            virenbar
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
