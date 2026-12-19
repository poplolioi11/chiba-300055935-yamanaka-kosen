# 《加賀国山中鉱泉試験成蹟表》（明治，千葉大學附屬圖書館亥鼻分館，國書 300055935） / Kaga no kuni Yamanaka kōsen shiken seisekihyō — Mineral water at Yamanaka Hot Springs, Japan

《加賀国山中鉱泉試験成蹟表》是日本加賀國山中溫泉的「いづみ」刊行的單張印本，千葉大學附屬圖書館亥鼻分館將它著錄為明治時期。花草邊框內先列泉質與成分，再將病名及其片假名旁訓置於說明上方，分述當時對外浴與飲用的看法。這份史料可用來研究溫泉業者如何向旅客介紹水質檢驗結果，以及醫學用語的日文讀法。

全張 23 欄，含逐欄本、連讀本、旁訓表與原圖連結。提供 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。未經人工全文校訂。

Kaga no kuni Yamanaka kōsen shiken seisekihyō is a single sheet issued by Izumi (いづみ) at Yamanaka Hot Springs in Kaga, Japan. Chiba University Library, Inohana Library, dates it to the Meiji era. Within a floral border, the sheet lists properties and constituents of the water and sets disease names with small katakana readings above descriptions of bathing and drinking. It documents the language of spa promotion and medical terminology in Japan.

All 23 columns are included in TXT, JSON, TSV, TEI XML and PDF, with a reading edition, a separate index of phonetic glosses and links to the scan. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25418198) · [系列 DOI](https://doi.org/10.5281/zenodo.25418143) · [國書資料庫](https://kokusho.nijl.ac.jp/biblio/300055935) · [原圖](https://kokusho.nijl.ac.jp/api/iiif/300055935/v4/CBUL/CBUL-50101/CBUL-50101-00001.tif/full/7216,/0/default.jpg) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055935/manifest) · [千葉大學著錄](https://iiif.ll.chiba-u.jp/mmd/manifest/150/2546.json)

## 閱讀與引用 · Reading the sheet

[閱讀 PDF](reading.pdf)　[連讀文字](reading.txt)　[逐欄本](columns.txt)　[振假名](glosses.tsv)　[原表病名及所附說明](entries.tsv)

底本是一張橫幅，直書由右向左。四區是編輯定位單位。例見 T2-02 上端的病名，下方說明續入 T2-03，對照 [entries.tsv](entries.tsv) 可一起查找。「外浴之効」共九項，第三區仍屬此欄題。第四區轉入「飲用之効」和附記。未填的月、日不當缺字。

〖 〗表示暫讀，□ 表示殘缺或未辨，空格區隔表項。保留原件的歷史用語，未加現代標點。 花草邊框與紙痕不入正文。依館目題名檢索，引用字形請看原欄本。對照 [初錄版](https://github.com/poplolioi11/chiba-300055935-yamanaka-kosen/tree/v0.1.0) 及 [校訂紀錄](changes.json)。

The horizontal sheet is read down each column, from right to left. Four editorial zones locate the text. The first two entries continue into the next column. The third zone continues the same list. Month and day were left blank. The title in the catalogue can differ in spelling from the print. 〖 〗 flags a tentative reading and □ an unresolved gap of unknown length. The floral border and paper marks are excluded.

- [book.json](book.json) · [columns.tsv](columns.tsv) · [book.tei.xml](book.tei.xml) — 23 columns in source order. The XML preserves line text and marks uncertainty. See the JSON for glosses.
- [glosses.tsv](glosses.tsv) — 旁訓 43 組。For each column, start is inclusive and end exclusive. Count Unicode code points after removing 〖 and 〗, retaining spaces and □. Each gloss is a proposed reading and attachment.
- [uncertainty.tsv](uncertainty.tsv) — 正文 4 組標記。Offsets here include the brackets. See [annotations.tsv](annotations.tsv) for additional qualifications and [frames.tsv](frames.tsv) for the image fingerprint.
- [changes.json](changes.json) — 正文位置從零計，略去暫讀括號。編號含 -ruby 的條目對照整欄旁訓。The log includes retained readings. Offsets exclude uncertainty brackets. A ruby entry records a column of glosses in sequence.

初錄版 PDF 第 2 頁的九項起欄碼未顯示，本版已補上。原欄對應仍可查各版的 entries.tsv。The nine entry labels missing from page 2 of the initial PDF are visible in this edition.

## 字形檢索 · Finding rare forms

正文有四處暫讀，另有兩處旁訓暫讀，分見 [uncertainty.tsv](uncertainty.tsv) 及 [glosses.tsv](glosses.tsv) 裡的 〖 〗。

T1-02、T1-06 的「𪉩」是「鹽」的異體，見[教育部《異體字字典》A04751-004](https://dict.variants.moe.edu.tw/dictView.jsp?ID=52855)。T3-05 暫讀為「痳」「𤻞」（後字 U+24EDE）。T4-05 的「𛀆」暫依「以」字母的變體假名（U+1B006）轉寫，館目作「いづみ」。裝置缺字時可開啟 [PDF](reading.pdf) 對照，字型只近似印面。The PDF embeds fonts for the rare characters and the historical kana. Tentative readings remain marked.

## Methods

<p>兩份讀稿分開完成並留存後，依全幅與局部放大影像逐欄核對正文、旁訓與表列關係。原欄本保留字形與分欄。閱讀本接合續欄，旁訓另表，不插入正文。</p><p>Two isolated AI readings were preserved before comparison. Each column, including its glosses and layout, was checked against the full image and enlarged details. The reading text joins continuations. Kana readings are indexed separately.</p>

## Notes

<p>「加賀国山中鉱泉試験成蹟表」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 國書資料庫列 62849～45，千葉大學古醫書目錄列 00022330。月日未填。原件所述療效只作歷史資料。</p><p>Source DOI 10.20730/300055935. The NIJL catalogue lists 62849–45 and Chiba lists 00022330. Month and day are blank. Historical claims are reproduced for research only. No library image is distributed.</p>

AI 判讀可能有誤。未經人工全文雙校、專家審定或準確率量測。館方圖像、專用程式與私有工作紀錄未附。AI readings may share errors. No accuracy estimate, expert review or full image-to-text rerun is supplied.

## 引用與訂正 · Citation and corrections

Chu, Chen-Yu (曲宸宇). (2026). *《加賀国山中鉱泉試験成蹟表》（明治，千葉大學附屬圖書館亥鼻分館，國書 300055935） / Kaga no kuni Yamanaka kōsen shiken seisekihyō — Mineral water at Yamanaka Hot Springs, Japan*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25418198

Please cite the version DOI and column ID with any correction. [GitHub Issues](https://github.com/poplolioi11/chiba-300055935-yamanaka-kosen/issues) · [授權與範圍](LICENSE.md)
