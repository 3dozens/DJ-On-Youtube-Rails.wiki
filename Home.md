## 音楽再生
1. ブラウザからXHRを投げる
1. リクエストを受け取り、RailsからKernel#`を使ってyoutube-dlを走らせYoutubeから動画をダウンロード
2. 音声ファイルを切り出す
3. 音声ファイルをレスポンス
4. ブラウザが受けとる
5. WebAudioAPIでゴニョゴニョする
6. 再生！

開発手順
1. まずはyoutube-dlで動画を取ってきて、音声ファイルを抜き出せるようにしましょう
2. RailsのXHRの受け口のルーティングをしましょう
3. アクションとか作りこみましょう

## CentOSの環境設定
* `youtube-dl`を`/user/local/bin`に配置
* [動画変換ソフトFFmpegをCentOS6.6にインストール](http://takeshiyako.blogspot.jp/2015/03/ffmpeg-centos6.html)を参考にffmpegをインストール

```bash
# youtube-dlをインストール
sudo curl https://yt-dl.org/latest/youtube-dl -o /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl

# yumライブラリをインストール 
yum -y install autoconf automake make gcc gcc-c++ pkgconfig wget libtool zlib-devel
yum -y install http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
yum -y install --enablerepo=epel yasm

# x264 をインストール 
cd /usr/local/src
git clone git://git.videolan.org/x264
cd x264
./configure --enable-shared
make
porg -lD make install

# fdk-aac をインストール 
cd /usr/local/src
git clone --depth 1 git://github.com/mstorsjo/fdk-aac.git
cd fdk-aac
autoreconf -fiv
./configure
make
porg -lD make install

# ライブラリ設定 
$ export LD_LIBRARY_PATH=/usr/local/lib/
$ echo /usr/local/lib > /etc/ld.so.conf.d/custom-libs.conf
$ ldconfig

# ffmpeg のインストール 
cd /usr/local/src
git clone git://source.ffmpeg.org/ffmpeg.git ffmpeg # めっさ時間かかる
cd ffmpeg
./configure --enable-gpl --enable-nonfree --enable-libfdk_aac --enable-libx264 --enable-shared --arch=x86_64 --enable-pthreads
make # 15分くらいかかる(MBP)
make install

# 上記ので上手く動かなかったので、ライブラリの設定をやり直し
vi /etc/ld.so.conf
# 追記: /usr/local/lib
/sbin/ldconfig
```

