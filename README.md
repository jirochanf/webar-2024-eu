ターゲット２で動画再生ができない理由
マーカーの創出がうまく行ってなく　認識が不十分のため　クリックそのものができていないのが理由では
動画再生ができない時はカーソルが手のマークに変わっているか確認が必要

ファイル説明
denshi4.html
電子教科書　４ターゲットに対応　動画再生もそれぞれに可能



index.html   mindar  iOS18で動画再生できなかったが、webmにmp4を入れると再生できた
hiroに変更してみる


kansei-mind2.html  mindarの利用　マルチターゲットでかつマルチ動画再生可能、クリックリンク先に遷移可能

kansei.html   hiro  動画再生可能


a-frame  ar.jsの基本構造

<html>
  <head>
    スクリプト読み込み
    <script src="https://aframe.io/releases/1.4.2/aframe.min.js"></script>
    <script src="https://raw.githack.com/AR-js-org/AR.js/master/aframe/build/aframe-ar.js"></script>
  </head>
  <body>
 
    ARシーン創出
    <a-scene embedded arjs>
 　　部材の登録
      <a-assets>
        <image
          id="thumbnail"
          src="https://cdn.glitch.global/a575940f-5bb4-4d84-b1ec-39de683638f7/small-las.png?v=1726967266097"
        ></image>
      </a-assets>
    マーカー指定
      <a-marker preset="hiro">
    部材の配置
        <a-image
          id="thumbnailImg"
          src="#thumbnail"
          width="3.2"
          height="1.8"
          position="0 0 0"
          rotation="-90 0 0"
          visible="true"
        ></a-image>
      </a-marker>
    マーカー終了
      カメラ登録
      <a-entity camera cursor="fuse: false; rayOrigin: mouse;"></a-entity>
      シーン終了
    </a-scene>
    
  </body>
</html>






////////////////////////////////////
教材
pic.html      Hiro 画像表示
画像を表示

video.html　　 Hiro Javascripts 動画再生

3d.html   modelviewr  3dmodelhyouji 



zminimal.html
webar の最も簡単な例　　 a-frame ar-js Mind-ar を使い　平面を表示する


main18.js
動画再生のためのjavascripts



