# YouTube Music Live for Home Assistant

Custom Home Assistant integration (`youtube_music_live`) for the existing YouTube Music Live HAOS app. The playback server remains in [HausCheckHAOS](https://github.com/andreassamitsch/HausCheckHAOS/tree/main/yt_audio_live).

The integration exposes the media player, queue, radio controls, service actions and dashboard card resources. It uses the existing local app URL and API key; never commit credentials.

## Updates

The integration is maintained independently of HausCheckAIExchange. Releases use the version in `custom_components/youtube_music_live/manifest.json`.

The initial migration preserves the existing integration domain and runtime code. Do not remove the Home Assistant configuration entry when switching repository sources.
