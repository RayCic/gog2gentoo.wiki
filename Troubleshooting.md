# Troubleshooting

1. please start games from your favorite GUI's menu or from /usr/games/bin directory by running related wrapper! Starting directly from /opt directory installation **may** cause problems, because game wrappers may contain special preparation code.

2. I can not test all possible USE flag combinations, so use following suggestions

    * **disable**:

        * _bundled-libs_ - this flag is last resort flag if something goes wrong when this flag is disabled. Until now I did not found any game which require it

    * **enable**:

        * one of following: _alsa oss pulseaudio_

    * **not tested and probably not working**:

        * _bundled-libs_ + _pulseaudio_

        * _bundled-libs_ + _nas_

    * **just not tested**:

        * _nas_

        * _oss_
