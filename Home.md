Welcome to the ExifFrameClip wiki!
# 使用想定
外部アプリケーションで開く操作で生成処理するような使い方を目的としている為  
実行時引数にファイルが指定されていた物を設定に従い処理する仕様です

# 設定ファイル詳細
* FrameColor `#FFFFFF` WEBカラーコード
  > フレームの描画に使用される色を指定
* FrameRatio `0.02` フレームの幅比率
  > フレームの描画に使用される画像に対しての比率を指定
* CopyMode `false` 論理型
  > アプリケーションによってはファイルコピーモードでない場合にフリーズ等を伴う場合にテンポラリを生成する機能
* CopyModeJpegQuality `90` %指定
  > CopyModeの一時ファイルのJPEG品質
* Replace `{}` JSON
  > メタデータ内文字列の置き換え機能
  > `{"EXIF TAG NAME": {"対象文字" : "置き換え後"}}`
  > 対象文字及び置き換え後は正規表現で取り扱われる
* Label `[{}]` JSON ARRAY
  > 画像に印加する文字列の設定
  > ### {}内項目詳細
  > #### MatchTest `<FNumber>!=` 文字列(この場合はFNumberタグが存在する場合のみを指定)
  > > <TAG_NAME>と比較演算子で条件を限定<*TAG_NAME>とタグ名前に*を付与するとReplace処理後で比較  
  > > 条件は不一致"!="もしくは一致"=="が使用可能  
  > > 複数はAND演算"&&"のみ使用可能
  > #### FontName `Source Sans Pro` 名称
  > > フォント指定
  > #### FontBold `false` 論理型
  > > フォント太字指定
  > #### FontSize `0.7` 比率
  > > フォントサイズ指定
  > #### FontColor `#FFFFFF` WEBカラーコード
  > > フォント色指定
  > #### Alignment `CENTER` "LEFT"or"CENTER"or"RIGHT"
  > > 描画位置指定
  > #### AfterSpace `0.25` 比率
  > > 描画後余白自身の描画からの比率指定
  > #### Format `<Make>` 文字列
  > > <TAG_NAME>がタグ文字列に変換される  
  > > <接頭辞+TAG_NAME+接尾辞>のようにするとタグが存在する場合に接頭辞・接尾辞を入れ込める