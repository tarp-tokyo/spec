# TARP Memo — 技術開示書 / Technical Disclosure

**アカウント不要の付箋ボードにおける、カード単位の端末間暗号化共有・署名付きチャット付箋・端末間同期**  
**Account-less Sticky-Note Board with Per-Card End-to-End Encrypted Sharing, Signed Chat Notes, and Device Sync**

| 項目 / Field | 内容 / Value |
|---|---|
| 文書ID / Document ID | TARP-MEMO-TD-001 |
| 版 / Version | 1.15 — 防衛公開 / Defensive publication |
| 文書作成日 / Preparation date | 2026-12-08, Asia/Tokyo |
| 著者・公開者 / Author and publisher | tarp.tokyo |
| 文書ライセンス / Document license | TARP Tools License — https://tools.tarp.tokyo/terms/ |
| 前版の公開記録 / Prior release record | v1.0：2026-12-08 16:06:19 JST（commit 751747b）。v1.1：2026-12-08 16:24:35 JST（commit 8c417eb）。v1.2：2026-12-08 16:34:56 JST（commit 9f931fe）。v1.3：2026-12-08 16:54:52 JST（commit ed70ee5）。v1.4：2026-12-08 17:05:32 JST（commit 3ef903b）。v1.5：2026-12-08 17:21:58 JST（commit 93bda1e）。v1.6：2026-12-08 17:30:43 JST（commit 671c49b）。v1.7：2026-12-08 21:00:47 JST（commit 092929a）。v1.8：2026-12-08 21:25:07 JST（commit 1379d62）。v1.10：2026-12-08 22:04:12 JST（commit f84fe58）。v1.11：2026-12-08 22:29:28 JST（commit e17f8fb）。v1.12：2026-12-08 22:37:55 JST（commit 0ce4749）。v1.13：2026-12-08 22:50:46 JST（commit e5ed9be）。v1.14：2026-12-08 22:56:49 JST（commit 22890fc）。第13節 / v1.0: 2026-12-08 16:06:19 JST (commit 751747b). v1.1: 2026-12-08 16:24:35 JST (commit 8c417eb). v1.2: 2026-12-08 16:34:56 JST (commit 9f931fe). v1.3: 2026-12-08 16:54:52 JST (commit ed70ee5). v1.4: 2026-12-08 17:05:32 JST (commit 3ef903b). v1.5: 2026-12-08 17:21:58 JST (commit 93bda1e). v1.6: 2026-12-08 17:30:43 JST (commit 671c49b). v1.7: 2026-12-08 21:00:47 JST (commit 092929a). v1.8: 2026-12-08 21:25:07 JST (commit 1379d62). v1.10: 2026-12-08 22:04:12 JST (commit f84fe58). v1.11: 2026-12-08 22:29:28 JST (commit e17f8fb). v1.12: 2026-12-08 22:37:55 JST (commit 0ce4749). v1.13: 2026-12-08 22:50:46 JST (commit e5ed9be). v1.14: 2026-12-08 22:56:49 JST (commit 22890fc). See Section 13 |
| 本版の実際の公開日時 / Actual public release time of this version | 2026-12-09 09:03:50 JST（commit c5c8f68）。第13節 / See Section 13 |
| 公開URL / Public URL | https://github.com/tarp-tokyo/spec/blob/main/tarp-memo.md |
| 対象サービス / Service | TARP Memo — https://memo.tarp.tokyo/ |
| 実装状態 / Implementation status | 実施形態A〜E（実装・本番配信済み。Aの集中モードはv1.7、OUTLINEのドラッグ＆ドロップ・書き方の選択・削除はv1.8、保留の印・手書き・画像はv1.10、Dの形式の版による古いアプリの同期の拒否はv1.11、Aのペンの接触の扱いと空の新しいカードへの付け足しはv1.12、手書きの用紙はv1.13、開いていた画面の記憶はv1.14、Dの画像の本体の同期はv1.15、Cのリアクションと取り消しはv1.1、相手に見える既読はv1.2、メンバーを外す・招待の停止・以前のやり取りの読み戻しはv1.3、即時の合図はv1.4、プッシュ通知はv1.5、古い追記の読み込みはv1.6）。実施形態Fは提案（子孫ごとの共有、v1.8）/ Embodiments A–E implemented and deployed (focus mode in A added in v1.7, outline drag and drop, writing styles and deletion in v1.8, hold marks, handwriting and images in v1.10, refusing sync from outdated apps by format version in D in v1.11, pen-touch handling and adding to blank new cards in A in v1.12, handwriting paper in A in v1.13, remembering the open view in A in v1.14, syncing image data in D in v1.15, reactions and retraction in C added in v1.1, read receipts visible to others in v1.2, member removal, invite suspension and restoring earlier conversations in v1.3, immediate hints in v1.4, push notifications in v1.5, loading older notes in v1.6); Embodiment F proposed (sharing with descendants, v1.8) |

## 1. 目的・範囲 / Purpose and scope

**日本語：** 本書はTARP Memoの技術構成と具体的な実施形態を、防衛公開に使用できる形で記録する。開示する内容は次のとおり：一つの文書をカード画面（THINK）と階層画面（OUTLINE）の二つで扱う端末内保存の付箋ボード、アカウントを使わずURLの断片に鍵を置くカード単位の端末間暗号化共有、共有鍵を全員が持つ集団の中で送信者を確かめる署名付きのチャット付箋と未読の扱い、レコード単位で暗号化してマージするアカウント不要の端末間同期、およびこれらの提案的な拡張。

**English:** This document records the technical arrangement and concrete embodiments of TARP Memo in a form intended for defensive publication. It discloses: a locally stored sticky-note board that handles one document through a card canvas (THINK) and a hierarchy view (OUTLINE); account-less, per-card end-to-end encrypted sharing that places the key in the URL fragment; signed chat notes that verify the sender within a group whose members all hold the shared key, together with unread handling; account-less device sync that encrypts and merges per record; and proposed extensions of these.

**日本語：** 防衛公開は技術内容を公衆に利用可能とすることを目的とするが、先行技術としての扱いは公開時期・開示内容・法域・評価対象の請求項に依存する。本書は新規性、特許性、非侵害、他者による特許取得の全面的な阻止を保証しない。公開は自己の将来の特許出願にも影響し得る。公開と、著作権・ソフトウェア・素材の利用許諾は別であり、本書の利用条件は第14節のTARP Tools Licenseに従う。

**English:** Defensive publication aims to make technical information available to the public, but its treatment as prior art depends on timing, disclosure content, jurisdiction, and the claims being evaluated. This document does not guarantee novelty, patentability, non-infringement, or prevention of all later patents. Publication may also affect the originator's own future patent applications. Public disclosure is distinct from licensing of copyright, software, or assets; use of this document is governed by the TARP Tools License in Section 14.

## 2. 由来と状態区分 / Provenance and status categories

**日本語：** 本版は「TARP Memo 技術仕様書」0.26.0、実装設計書（カード共有・端末間同期・チャット付箋）、および2026-12-08までの実装と検証の記録に基づく。

**English:** This edition is based on the "TARP Memo Technical Specification" 0.26.0, the implementation design documents (card sharing, device sync, chat notes), and records of implementation and verification up to 2026-12-08.

| 状態 / Status | 内容 / Content |
|---|---|
| 実装・本番配信済み / Implemented and deployed | 実施形態A（ボードと二つの画面、集中モード、OUTLINEのドラッグ＆ドロップ・書き方の選択・削除、保留の印、手書き、画像）、B（カード単位の暗号化共有）、C（署名付きチャット付箋、未読・通知、リアクションと取り消し、相手に見える既読、メンバーを外す・招待の停止、以前のやり取りの読み戻し、即時の合図、端末で復号するプッシュ通知、古い追記の読み込み）、D（端末間同期、画像の本体の同期）、E（ズーム・ミニマップ・背景）/ Embodiments A (board and two views, focus mode, outline drag and drop, writing styles and deletion, hold marks, handwriting, images), B (per-card encrypted sharing), C (signed chat notes, unread and notifications, reactions and retraction, read receipts visible to others, member removal and invite suspension, restoring earlier conversations, immediate hints, push notifications decrypted on the device, loading older notes), D (device sync, including image data), E (zoom, minimap, backgrounds) |
| 提案実施形態 / Proposed embodiments | 実施形態F（共有したカードの子孫も同じ共有に含める。第11節）/ Embodiment F (including a shared card's descendants in the same share; see Section 11) |

## 3. 技術分野・課題・概要 / Technical field, problems, and abstract

**日本語：** 技術分野は、ブラウザで動く個人用メモ、端末間暗号化（E2EE）、グループでのメッセージ、オフライン優先の同期である。既存の構成には次の課題がある。

- 共有や同期のためにアカウント（メールアドレス等）を作らせると、書き始めるまでの障壁が大きく、運営者が個人情報を持つことになる。
- 共有を文書・フォルダ単位で行うと、一枚のメモだけを渡したい場面で余計な内容まで渡る。
- 複数人が同じ対称鍵を持つ暗号化では、鍵だけでは「誰が書いたか」を証明できず、参加者の誰でも他人の名前で書き込める。
- 端末間同期を文書単位の上書きで行うと、別々の端末での編集が失われる。暗号化したまま同期すると、サーバーで差分の統合ができない。
- 未読の判定に送り手の時計を使うと、時計のずれで未読を取りこぼす。

**English:** The technical field covers browser-based personal notes, end-to-end encryption (E2EE), group messaging, and offline-first synchronization. Existing arrangements have the following problems:

- Requiring an account (such as an e-mail address) for sharing or sync raises the barrier to start writing and makes the operator hold personal data.
- Sharing at document or folder granularity sends more than intended when only one note should be handed over.
- When several people hold the same symmetric key, the key alone cannot prove who wrote something, so any participant can write under another person's name.
- Syncing by overwriting whole documents loses edits made on different devices; syncing while encrypted prevents the server from merging differences.
- Using the sender's clock to decide what is unread misses messages when clocks drift.

**日本語：** 開示する構成では、文書を端末内に保存し、カード一枚ごとに乱数の内容鍵を作ってURLの断片（`#`以降）に置き、サーバーには暗号文と、鍵から一方向に導いた招待トークンのハッシュだけを渡す。チャット付箋では、内容鍵とは別にメンバーごとの署名鍵を持たせ、サーバーがトークンから記録した送信者と、暗号文の中の送信者と署名の三つが一致するものだけを本人の発言とする。端末間同期では、文書をカード・つながり・資格情報などのレコードに分け、レコードIDも鍵付きハッシュで隠したうえで、端末側で三方向マージを行う。

**English:** In the disclosed arrangement, the document is stored on the device; for each card a random content key is created and placed in the URL fragment (after `#`), and the server receives only ciphertext and the hash of an invite token derived one-way from the key. For chat notes, each member holds a signing key separate from the content key, and a message is attributed to a member only when three things agree: the sender recorded by the server from the token, the sender stated inside the ciphertext, and the signature. For device sync, the document is split into records (cards, links, credentials and so on), record IDs are hidden with a keyed hash, and devices perform three-way merges themselves.

## 4. システム構成 / System architecture

**日本語：**

- クライアント：ブラウザ上の単一ページアプリ。保存は IndexedDB（文書・メタ情報・共有の資格情報・同期の設定と確認済みの値）。暗号と署名はブラウザ標準の Web Crypto API。
- サーバー：同一オリジンの `/api/*` に置く一台の Node.js（Hono）と SQLite。暗号文・トークンのハッシュ・版番号だけを保存する。
- 配信：静的ファイルとAPIを同じホストから配り、Content-Security-Policy で外部のスクリプト・画像・通信を読み込めないようにする。

**English:**

- Client: a single-page application in the browser. Storage is IndexedDB (documents, metadata, share credentials, sync settings and confirmed values). Encryption and signing use the browser's standard Web Crypto API.
- Server: one Node.js (Hono) process with SQLite at same-origin `/api/*`. It stores only ciphertext, token hashes, and revision numbers.
- Delivery: static files and the API are served from the same host, and a Content-Security-Policy prevents loading external scripts, images, or connections.

## 5. データモデル / Data model

**日本語：** 文書はカードの配列とつながりの配列を持つ。カードは本文（Markdown）、THINK上の座標と大きさ、色、親カードID（階層の唯一の正本）、同じ親の中での並び順（分数インデックスのキー）、生成順を持ち、任意で保留の印、手書き（点の列）、画像の参照（画像ID・縦横の大きさ・説明）を持つ。共有中のカードは、共有の参照（共有ID・役割・状態・確認済みの内容 `base`・端末の最新の内容 `state`・追記・メンバー・既読の位置）を持つ。秘密情報（トークン・内容鍵・署名鍵）は文書と別のストアに置く。

**English:** A document holds an array of cards and an array of links. A card holds its text (Markdown), position and size on THINK, colour, parent card ID (the single source of hierarchy), an order key among siblings (a fractional-indexing key), and a creation sequence, and optionally a hold mark, handwriting (sequences of points), and image references (image ID, width and height, description). A shared card holds a share reference (share ID, role, status, confirmed content `base`, the device's latest content `state`, notes, members, and read position). Secrets (tokens, content keys, signing keys) are kept in a store separate from the document.

## 6. 実施形態A：一つの文書の二つの画面（実装） / Embodiment A: two views of one document (implemented)

**日本語：**

1. THINK は論理座標上の付箋を自由に置く画面、OUTLINE は同じカードを親子の階層として並べる画面である。両者は同じカード配列を表示し、変換や複製を行わない。どちらの画面を開いていたかは文書ではなく端末の設定として保存し、読み直したときは同じ画面で開く。ほかの端末には同期しない。
2. 階層は親カードIDだけで表す。OUTLINE で字下げを変えると親カードIDが変わり、THINK の座標は変えない。THINK では親子を点線で自動的に結ぶ。
3. 親子とは別に、カード同士を無向のつながりで結べる。つながりの端点はIDの小さい方を先にして正規化し、重複・自己・親子のつながりを作らない。
4. 操作は「現在の文書＋コマンド → 新しい文書」の純粋関数として表し、IDと時刻をコマンドに含めることで、同じ入力から同じ結果を得る。
5. 集中モード：どちらの画面からも、1枚のカードを画面の中央に大きく開ける。周りを暗くしたモーダルのダイアログとして開き、チャット付箋はそのままチャットとして、ほかのカードは大きなエディタとして使う。開いている間、そのカードの編集はダイアログの中だけで行い、ボードやアウトラインの同じカードは編集の状態にしない。狭い画面では画面いっぱいに近い大きさにし、ブラウザの見えている領域（visual viewport）の高さと位置に合わせることで、ソフトウェアキーボードが開いても入力欄が隠れないようにする。Escは編集中なら編集だけを終え、もう一度で閉じる。開いているカードのIDは文書ではなく端末の設定として保存し、アプリを開き直すと、そのカードがまだあれば同じカードを集中モードで開く。ほかの端末や共有の相手には伝えない。
6. OUTLINEのドラッグ＆ドロップ：各行のつまみを引くと、指の位置の行と、その行の中の位置で移す先を決める。行の上側の帯（行の高さの3割、上限あり）に落とすとその行の直前、下側の帯なら直後、真ん中ならその行の子の末尾に入る。下側に落とした行に子があれば、子は行の直下に並んで見えるため、最初の子の前に入れる。自分自身と子孫には落とせず、いまと同じ位置なら何もしない。移すのは親カードIDと兄弟の順序キー（分数インデックス）だけで、子孫ごと移り、THINKの座標は変えない。先頭に置くために、順序キーは「この兄弟の直前」も指定できる。一覧の端に近づくと自動でスクロールする。つまみにフォーカスして↑↓で前後の行へ、←→で階層を変えられ、ポインターがなくても同じ移動ができる。
7. OUTLINEの書き方の選択：端末ごとの設定で、タイトルのEnterの意味を選べる。アウトライナー式では、タイトルのEnterでその項目のすぐ下に次の項目を作り（子のある項目では最初の子として）、本文へはShift+Enterか↓で移る。空の項目でEnterを押すと1つ上の階層へ移し、空の項目でBackspaceを押すと項目を消して直前の項目の末尾から書き続ける。メモ式では、タイトルのEnterで本文へ移る。どちらでもIMEの変換を確定するEnterでは動かない。項目は行のボタンからも削除でき、子孫や共有中のカードを含むときは確認する。
8. 保留の印：カードに真偽値の印を持たせ、右上の角を折った形（ドッグイヤー）で表示する。文書の項目として保存し、本人の端末間同期では運ぶが、共有の内容には含めない。
9. 手書き：線を画像ではなく点の列として持つ。座標はカードの幅を1,000とする論理座標で整数に丸め、各点に筆圧を持たせる。線ごとに色と太さを持ち、点と筆圧から輪郭を求めて塗りつぶしたSVGのパスで描くため、拡大してもにじまない。1枚あたりの点の数に上限（12,000点）を設け、端末間同期のレコード1件に本文と一緒に収まるようにする。ボードの上では指やマウスの動きがボードの移動と衝突するため、書くのは集中モードの中だけで行い、ボードとOUTLINEには縮小して表示する。一度ペン（pointerType が pen）の入力を受けると、以後は指の接触では書かず、指はスクロールに使う。1本の線を書いている間は、ほかのポインター（手のひら・別の指）を無視する。ペンを使い始めた後は指でスクロールできるよう書く場所のタッチ操作を縦のスクロールに限って許すが、ブラウザによってはこの指定がペンにも効き、ペンでもスクロールしてしまう。そこで書く場所のタッチ開始・移動の通知を受け、接触の種類がペン（touchType が stylus）のものと、線を書いている間のすべての接触について、既定の動作（スクロール）を取り消す。ポインターの通知はそのまま届くため、ペンは書き続けられ、指だけがスクロールに使われる。消しゴムは線ごと消し、ペンの消しゴム側でも働く。用紙を方眼（既定）・横罫・ドット方眼・無地から選べ、用紙は手書きと一緒にカードに保存して（既定の方眼のときは保存しない）、ボードとOUTLINEの縮小表示にも使う。模様は線と同じ論理座標の繰り返し模様として描き、線の太さは表示の倍率によらず一定にするため、縮めても罫の間隔と線の位置の関係が変わらない。新しい手書きの用紙は、その端末で最後に選んだものとする。取り消し・やり直しを持ち、下端の近くまで書くと書く場所を下に広げる。本人の端末間同期では運び、共有の内容には含めない。
10. 画像：画像を端末でJPEG（長辺1,600px）に描き直してから保存し、元のファイルは保存しない。描き直しにより位置情報などのメタデータは落ちる。画像の本体は文書と別のストアに乱数のIDで置き、カードは画像ID・縦横の大きさ・説明だけを持つ（1枚のカードに12枚まで）。縦横の大きさを持つため、読み込みの前から表示の場所を確保できる。画像は data URL で表示し、コンテンツセキュリティポリシーに新しい読み込み元を足さない。手元にない画像は「この端末にない画像」として場所だけを示す。JSONの書き出しには文書が参照している画像の本体を含め、読み込みでは文書が参照するIDの、JPEG・PNG・WebPの data URL だけを受け取る。どのカードも参照しなくなった画像は、作ってから一定時間（1時間）を過ぎたものだけを起動の後に消し、直前の操作の取り消しで戻る画像を残す。端末間同期では、カードの画像の参照はカードのレコードで、画像の本体は別の流れ（9.4）で運ぶ。共有の内容には含めない。題名のないカードは、手書きがあれば「手書き」、画像があれば「画像」と呼んで表示・読み上げに使い、本文が空でも手書きか画像があれば空のカードとして捨てない。
11. 空の新しいカードへの付け足し：作ったばかりのカードは、本文がないまま編集を終えると捨てる。ただし、編集中にそのカードの上部の操作（メニュー・集中モードの入口）へポインターを下ろすかフォーカスを移したときは、その時点の編集の終了では捨てずに残し、メニューや集中モードから画像・手書きを付けられるようにする。残したカードは覚えておき、集中モードを何も付けずに閉じたときにまだ空なら捨てる。ポインターを下ろした時点で覚えるため、ボタンを押してもフォーカスが移らない環境でも働く。

**English:**

1. THINK is a view for freely placing notes in logical coordinates; OUTLINE lists the same cards as a parent–child hierarchy. Both views display the same card array, with no conversion or duplication. Which view was open is stored as a device setting, not in the document, and the same view opens on reload; it is not synced to other devices.
2. Hierarchy is expressed only by the parent card ID. Changing indentation in OUTLINE changes the parent ID without changing THINK coordinates. THINK connects parents and children with dotted lines automatically.
3. Apart from parent–child relations, cards can be joined by undirected links. Link endpoints are normalized with the smaller ID first, and duplicate, self, or parent–child links are not created.
4. Operations are pure functions "current document + command → new document"; IDs and times are carried in the command so the same input always yields the same result.
5. Focus mode: from either view, one card can be opened large in the middle of the screen. It opens as a modal dialog with the surroundings dimmed; a chat note is used as a chat and other cards as a large editor. While it is open, that card is edited only inside the dialog, and the same card on the board or outline is not put into editing. On narrow screens it nearly fills the screen and follows the height and position of the browser's visible area (visual viewport), so the input stays visible when the software keyboard opens. Escape ends editing first and closes on a second press. The ID of the open card is stored as a device setting, not in the document; when the app is reopened, the same card opens in focus mode if it still exists. It is not conveyed to other devices or share members.
6. Outline drag and drop: dragging a row's grip determines the destination from the row under the pointer and the position within it. Dropping in the upper band of a row (30% of its height, capped) places the item just before that row, in the lower band just after it, and in the middle as that row's last child. When the row dropped below has children, which appear directly under it, the item goes before the first child. An item cannot be dropped on itself or its descendants, and a drop at the current position does nothing. Only the parent card ID and the sibling order key (fractional index) change; descendants move along and THINK coordinates are kept. To place an item first, the order can also be given as "just before this sibling". Nearing the edge of the list scrolls it automatically. With the grip focused, Up/Down move the item past the previous or next row and Left/Right change its level, so the same moves work without a pointer.
7. Choice of outline writing style: a per-device setting chooses what Enter in the title does. In outliner style, Enter in the title creates the next item directly below (as the first child if the item has children), and Shift+Enter or Down moves to the body. Enter on an empty item moves it up one level, and Backspace on an empty item removes it and continues at the end of the previous item. In memo style, Enter in the title moves to the body. In both, the Enter that confirms IME conversion does nothing. Items can also be deleted with a button on the row, with confirmation when descendants or shared cards are included.
8. Hold mark: a card can carry a boolean mark, shown as a folded top-right corner (dog-ear). It is stored as a field of the document, carried by the person's own device sync, and not included in shared content.
9. Handwriting: strokes are kept as sequences of points, not as images. Coordinates are logical coordinates with the card width as 1,000, rounded to integers, and each point carries pressure. Each stroke has a colour and width and is drawn as a filled SVG path whose outline is computed from the points and pressure, so it stays sharp when enlarged. The number of points per card is capped (12,000) so that it fits, with the text, in one device-sync record. Because finger and mouse movement on the board conflicts with panning, writing takes place only in focus mode, and the board and outline show a scaled-down rendering. Once pen input (pointerType pen) has been received, finger contact no longer draws and is used for scrolling. While one stroke is being drawn, other pointers (a palm or another finger) are ignored. After pen use begins, the writing area allows touch gestures for vertical scrolling only, so fingers can scroll; some browsers apply this to the pen as well, so the pen would scroll too. The writing area therefore listens for touch start and move events and cancels the default action (scrolling) for touches whose type is pen (touchType stylus) and for all touches while a stroke is being drawn. Pointer events still arrive, so the pen keeps drawing and only fingers scroll. The eraser removes whole strokes and also works from the pen's eraser end. The paper can be chosen from grid (default), lined, dot grid, and plain; it is stored on the card with the handwriting (not stored when it is the default grid) and is also used for the scaled-down rendering on the board and outline. The pattern is drawn as a repeating pattern in the same logical coordinates as the strokes, with a line width that stays constant regardless of display scale, so scaling down does not change the relation between ruling and strokes. New handwriting uses the paper last chosen on that device. Undo and redo are provided, and writing near the bottom edge extends the area downward. It is carried by the person's own device sync and not included in shared content.
10. Images: an image is re-encoded on the device as JPEG (long side 1,600px) before being stored, and the original file is not stored. Re-encoding drops metadata such as location. The image data is kept in a store separate from the document under a random ID, and the card holds only the image ID, width and height, and a description (up to 12 per card). Because the size is known, space can be reserved before the image loads. Images are displayed as data URLs, so no new source is added to the content security policy. An image not present on the device is shown as a placeholder saying so. A JSON export includes the data of images the document references; an import accepts only JPEG, PNG, or WebP data URLs for IDs the document references. Images no longer referenced by any card are deleted after start-up only once they are older than a set time (one hour), keeping images that undoing a recent operation would restore. Device sync carries a card's image references in the card record and the image data through a separate flow (9.4). Images are not included in shared content. A card without a title is called "handwriting" or "image" when it has handwriting or images, for display and screen readers, and a card with empty text but with handwriting or images is not discarded as empty.
11. Adding to blank new cards: a newly created card is discarded when editing ends with no text. However, when the pointer goes down on, or focus moves to, the card's top controls (menu, focus-mode entry) during editing, the card is kept at that end of editing so images or handwriting can be added from the menu or focus mode. The kept card is remembered and discarded if focus mode closes with nothing added and it is still blank. Because it is remembered at pointer-down, this works even in environments where pressing a button does not move focus.

## 7. 実施形態B：カード単位の端末間暗号化共有（実装） / Embodiment B: per-card end-to-end encrypted sharing (implemented)

### 7.1 鍵とURL / Keys and URL

**日本語：**

1. 作成者の端末が共有ID（128bitの乱数）と内容鍵（AES-GCMの256bit鍵）を作る。共有URLは `/s/<共有ID>#k=<内容鍵>` で、内容鍵はURLの断片にあるためブラウザはサーバーへ送らない。
2. 招待トークンを、内容鍵を入力鍵、共有IDを塩、固定の文字列を情報とするHKDF-SHA256で導く。サーバーには招待トークンのSHA-256だけを登録する。URLに秘密を二つ並べずに済み、サーバーは招待トークンから内容鍵を逆算できない。
3. 受け取った人は、URLから内容鍵を読み、招待トークンを導いて内容を取得・復号し、プレビューを見たうえで参加する。参加するとサーバーが参加トークン（256bitの乱数）を発行し、ハッシュだけを保存する。参加の後、アドレスバーと履歴から断片を消す。

**English:**

1. The creator's device creates a share ID (128-bit random) and a content key (256-bit AES-GCM key). The share URL is `/s/<shareId>#k=<contentKey>`; because the content key is in the fragment, the browser does not send it to the server.
2. An invite token is derived with HKDF-SHA256 using the content key as input keying material, the share ID as salt, and a fixed string as info. Only the SHA-256 of the invite token is registered with the server. This avoids placing two secrets in the URL, and the server cannot recover the content key from the invite token.
3. The recipient reads the content key from the URL, derives the invite token, fetches and decrypts the content, and joins after viewing a preview. On joining, the server issues a participant token (256-bit random) and stores only its hash. After joining, the fragment is removed from the address bar and history.

### 7.2 要素単位の暗号化 / Element-level encryption

**日本語：**

1. カードの本文と、本文中のチェックボックス行から取り出したタスクを、別々の要素として暗号化する。追記（チャットのメッセージ）も要素である。
2. 各要素は AES-256-GCM で暗号化し、追加認証データに「形式の版・共有ID・要素の種類・要素ID」を入れる。種類は本文・タスク・作成者の追記・参加者の追記・メンバーレコードを区別する。これにより、暗号文を別の共有・別の要素・別の書き手の区分へ差し替えると復号に失敗する。
3. 共有ごとに一本の版番号を持ち、どの要素が変わっても一つ進める。要素には最後に変わった版を記録し、クライアントは「この版より後に変わったもの」だけを受け取る。削除したタスクは墓標として差分で伝える。

**English:**

1. The card body and the tasks extracted from checkbox lines in the body are encrypted as separate elements. Notes (chat messages) are elements too.
2. Each element is encrypted with AES-256-GCM, with additional authenticated data of "format version, share ID, element kind, element ID". Kinds distinguish body, task, creator's note, participant's note, and member record. Moving a ciphertext to another share, element, or author category therefore fails decryption.
3. Each share has one revision counter, advanced whenever any element changes. Each element records the revision at which it last changed, and clients receive only what changed after a given revision. Deleted tasks are conveyed in the difference as tombstones.

### 7.3 未送信の変更を文書の中の差分として持つ / Pending changes as a difference inside the document

**日本語：** 送信待ちの操作を別の送信待ち行列に置かず、共有カードの中に「サーバーで確認済みの内容 `base`」と「端末の最新の内容 `state`」を持ち、その差分を未送信の変更とみなす。差分は文書と一緒に保存されるため、オフラインの間やタブを閉じても失われない。サーバーから差分が届いたら、端末で変えていない要素はサーバーの値に、変えた要素は端末の値にする三方向の取り込みを行う。各操作には変更内容から作る冪等キーを付け、応答が失われた再送が二重に適用されないようにする。

**English:** Instead of a separate outbox queue, a shared card holds "the content confirmed by the server, `base`" and "the device's latest content, `state`", and their difference is treated as the unsent change. Because the difference is saved with the document, it survives offline periods and closed tabs. When a difference arrives from the server, a three-way merge takes the server's value for elements the device did not change and the device's value for those it did. Each operation carries an idempotency key derived from its content, so a retry after a lost response is not applied twice.

### 7.4 権限と終了 / Permissions and ending

**日本語：** 本文の変更とタスクの追加・削除は作成者だけ、タスクのチェックと追記は参加者もできる。サーバーはトークンから役割を決めてこれを強制する。作成者が共有をやめると、サーバーは暗号文をその場で消してIDと終了記録だけを残し、各端末は共有の内容と追記（チャットでは名前付きの発言）を引用として本文に書き戻した普通のカードにする。

**English:** Only the creator can change the body or add and delete tasks; participants can also check tasks and write notes. The server determines the role from the token and enforces this. When the creator ends sharing, the server deletes the ciphertext immediately, keeping only the ID and an end record, and each device turns the card into an ordinary card with the shared content and notes (named messages for chats) written back into the body as quotations.

## 8. 実施形態C：署名付きのチャット付箋（実装） / Embodiment C: signed chat notes (implemented)

### 8.1 付箋の種類 / Note kind

**日本語：** 共有カードの本文の平文に「種類」を持たせ、作成者が「カード」と「チャット」を切り替える。種類は暗号文の中にあるためサーバーには分からず、全員の端末に同じ見た目で届く。チャットでは、追記を吹き出し（自分は右、他人は左）として付箋の中に表示し、入力欄を付箋の下に置く。チャット付箋は、普通のカードと見分けられるように、角を丸めた四角の左下に尻尾を付けた吹き出しの形で描く。THINK では話題ごとのチャット付箋をボードに並べ、OUTLINE では直近の数件と入力欄を項目の下に出す。

**English:** The plaintext of a shared card's body carries a "kind", which the creator switches between "card" and "chat". Because the kind is inside the ciphertext, the server cannot see it, and every device renders it the same way. In chat, notes are shown as bubbles inside the note (own on the right, others on the left), with the input at the bottom of the note. A chat note itself is drawn as a speech balloon (a rounded rectangle with a tail at the bottom left) so it can be told apart from ordinary cards. THINK lays out one chat note per topic on the board; OUTLINE shows the latest few messages and an input under the item.

### 8.2 メンバーと署名 / Members and signatures

**日本語：**

1. 各メンバー（作成者・参加者）は ECDSA P-256 の鍵ペアを作り、秘密鍵を自分の資格情報と一緒に端末に保存する。
2. メンバーIDは、作成者が固定値、参加者が参加時にサーバーが発行する128bitの値である。メンバーは、表示名と公開鍵を内容鍵で暗号化した「メンバーレコード」をサーバーに置く。サーバーは、トークンの持ち主が自分のメンバーIDのレコードだけを書き換えられるようにする。
3. 追記を送るとき、「共有ID・追記ID・メンバーID・作成時刻・本文」に対する署名と自分のメンバーIDを暗号文の中に入れる。メンバーIDを署名対象に含めるため、他人の署名付き追記を自分の名義に付け替えられない。
4. サーバーは追記を受け付けるとき、トークンから決まるメンバーIDを記録し、取得の応答で返す。
5. 受け取った端末は、(a) サーバーが記録したメンバーID、(b) 暗号文の中のメンバーID、(c) そのメンバーの公開鍵による署名の検証、の三つがそろったときだけ、その追記をそのメンバーの発言として名前付きで表示する。いずれかが合わないものは「確認できない送信者」と表示する。
6. 署名もメンバーIDも持たない追記（署名に対応する前の版から書かれたもの）は、名前を出さずに「作成者」「参加者」の区分だけで表示する。名前を名乗れないため、なりすましにはならず、古い版と混在できる。
7. 表示名は自由に名乗れるため、メンバーの印の色を公開鍵から決め、鍵の指紋を表示できるようにする。同じ名前を名乗る別人を見分けられる。

**English:**

1. Each member (creator or participant) creates an ECDSA P-256 key pair and stores the private key on the device together with its credentials.
2. The member ID is a fixed value for the creator and a 128-bit value issued by the server at join time for participants. Each member places on the server a "member record" containing a display name and public key, encrypted with the content key. The server lets a token holder rewrite only the record for its own member ID.
3. When sending a note, the device puts its member ID and a signature over "share ID, note ID, member ID, creation time, text" inside the ciphertext. Because the member ID is signed, another person's signed note cannot be re-attributed to oneself.
4. On accepting a note, the server records the member ID determined by the token and returns it in fetch responses.
5. A receiving device shows a note as a named message of a member only when (a) the member ID recorded by the server, (b) the member ID inside the ciphertext, and (c) verification of the signature with that member's public key all agree. Otherwise the note is shown as from an "unverifiable sender".
6. Notes with neither a signature nor a member ID (written by versions before signatures) are shown only by category, "creator" or "participant", without a name. Since no name can be claimed this way, it does not enable impersonation, and old and new versions can coexist.
7. Because display names can be chosen freely, the colour of a member's mark is derived from the public key and a key fingerprint can be shown, so different people using the same name can be told apart.

### 8.3 未読と通知 / Unread state and notifications

**日本語：**

1. 既読の位置を、送り手の時刻ではなくサーバーが追記に付けた版番号で持つ。未読は「既読の位置より新しい版の、自分以外の追記」である。端末の時計のずれに影響されず、同じ人の複数の端末でも同じ物差しで比べられる。
2. 既読の位置を持たない共有（古い版のもの、初めて取り込んだもの）は、今ある追記を既読として始める。参加したときは、プレビューで見た追記を既読にする。
3. 追記の一覧が画面に一定割合以上入り、タブが前面でフォーカスがあるまま一定時間（例：1秒）たったら既読にする。折りたたんだ一覧は開くまで既読にしない。
4. 未読の数を付箋と階層画面の項目にバッジで出し、ボード全体の縮図（ミニマップ）に未読のある付箋の点を出す。
5. 新しい未読が届いたとき、タブが表示されていて、その付箋が画面に見えていない場合だけ、右上に短い通知を出す。押すとその付箋へ表示を移す。同じ付箋の続報は一つにまとめ、既読になった付箋の通知は消す。タブのタイトルの先頭とアプリのアイコン（対応する環境）に未読の合計を出す。
6. 付箋ごとに通知を止められる。止めた付箋は、バッジを目立たない色で出し、通知・タイトル・アイコンの数には数えない。
7. 既読の位置は端末の中と、本人の端末間同期の中だけにあり、相手やサーバーには送らない。

**English:**

1. The read position is kept as the revision number the server assigned to notes, not the sender's time. Unread notes are "notes by others with a revision newer than the read position". This is unaffected by clock drift and comparable on the same person's multiple devices.
2. A share without a read position (from older versions, or imported for the first time) starts with existing notes marked read. On joining, notes seen in the preview are marked read.
3. Notes are marked read when the list is at least a set fraction on screen, the tab is in front and focused, and a set time (for example one second) has passed. A collapsed list is not marked read until opened.
4. The unread count is shown as a badge on the note and on the hierarchy item, and the board overview (minimap) shows a dot on notes with unread messages.
5. When new unread notes arrive, a short notification appears at the top right only if the tab is visible and that note is not on screen; pressing it moves the view to the note. Follow-ups for the same note are merged, and notifications for notes that become read are removed. The total unread count is shown at the start of the tab title and on the app icon where supported.
6. Notifications can be turned off per note. Such notes show the badge in a subdued colour and are not counted in notifications, title, or icon.
7. The read position exists only on the device and in the person's own device sync; it is not sent to other members or the server.

### 8.4 リアクションと取り消し / Reactions and retraction

**日本語：**

1. リアクションは、追記とは別の「イベント」として送る。中身は「種類（リアクション）・対象の追記ID・絵文字（決まった6種類のどれか）・付けるか外すか・メンバーID・時刻・署名」で、内容鍵で暗号化し、追加認証データの種類を「イベント」とする。署名の対象は「共有ID・イベントID・メンバーID・時刻・種類・対象・絵文字・付け外し」である。
2. サーバーはイベントを、トークンから決まるメンバーIDと版番号を付けて保存し、追記と同じ「この版より後」の差分で返す。サーバーには、どのメンバーがいつ何かを送ったかは見えるが、どの追記にどの絵文字を付けたかは見えない。イベントIDを冪等キーとし、同じイベントは一回だけ記録する。
3. 受け取った端末は、サーバーが記録したメンバーID、暗号文の中のメンバーID、署名の三つがそろうイベントだけを使う。そろわないものは表示しない（送り主を確かめられないリアクションには意味がないため）。同じ人・同じ追記・同じ絵文字については、版の新しいイベントが勝つ。
4. 取り消しはイベントではなく、追記を指定した取り消しの要求として送る。サーバーは、要求したトークンのメンバーIDと追記を書いたメンバーIDが同じことを確かめてから、その追記の暗号文を消し、「取り消した」という印と受け付けた時刻だけを残して版を進める。こうすると、後から参加した人や新しい端末にも本文が渡らない。書き手でない者の要求や、存在しない追記への要求は、権限の失効とは別の応答で返し、端末はその操作を捨てる。
5. サーバーは取り消した追記を、それを扱えると申告した版のクライアントにだけ返す。古いクライアントには返さず、古いクライアントの同期は壊れない。
6. 端末は、取り消した追記を「メッセージを取り消しました」と表示し、付いていたリアクションを消し、未読に数えず、共有を終えたときの書き戻しにも含めない。取り消す前に「すでに読まれている可能性がある」ことを知らせて確認を取る。
7. まだ送っていないリアクションと取り消しは、共有カードの中の送信待ちの一覧に保存する（オフラインでも失われない）。表示は、届いた状態の上に送信待ちの操作を重ねて作る。同じ追記・同じ絵文字への送信待ちは最後の一つだけを残す。端末間同期では両方の端末の一覧を合わせ、同じIDはサーバーで一回だけ適用される。まだ送っていない自分の追記の取り消しは、送らずに消す。

**English:**

1. A reaction is sent as an "event" separate from notes. Its content is "kind (reaction), target note ID, emoji (one of a fixed set of six), add or remove, member ID, time, signature", encrypted with the content key, with "event" as the kind in the additional authenticated data. The signature covers "share ID, event ID, member ID, time, kind, target, emoji, add/remove".
2. The server stores the event with the member ID determined by the token and a revision number, and returns it in the same "after this revision" difference as notes. The server can see which member sent something and when, but not which note received which emoji. The event ID serves as the idempotency key, so the same event is recorded once.
3. A receiving device uses only events where the member ID recorded by the server, the member ID inside the ciphertext, and the signature all agree. Others are not shown, because a reaction whose sender cannot be verified has no meaning. For the same person, note, and emoji, the event with the newer revision wins.
4. Retraction is sent not as an event but as a retraction request naming the note. The server checks that the member ID of the requesting token equals the member ID that wrote the note, then deletes the note's ciphertext, keeps only a "retracted" mark and the time it was accepted, and advances the revision. Members who join later and new devices therefore never receive the text. A request from someone other than the author, or for a nonexistent note, is answered with a response distinct from revoked access, and the device drops that operation.
5. The server returns retracted notes only to clients that declare a version able to handle them. Older clients do not receive them, and their sync does not break.
6. The device shows a retracted note as "message retracted", removes its reactions, does not count it as unread, and leaves it out of the write-back when sharing ends. Before retracting, it tells the user the message may already have been read and asks for confirmation.
7. Unsent reactions and retractions are saved in an outbox inside the shared card (not lost while offline). The display is built by layering pending operations over the received state. Only the last pending reaction for the same note and emoji is kept. Device sync combines both devices' outboxes, and the server applies each ID once. Retracting one's own note that has not yet been sent removes it without sending.

### 8.5 相手に見える既読 / Read receipts visible to others

**日本語：**

1. 各メンバーは、8.2のメンバーレコード（表示名と公開鍵を内容鍵で暗号化したもの）に「読んだ最後の追記の版」を入れて送る。サーバーに見えるのはメンバーレコードが更新された時刻と大きさだけで、どこまで読んだかは見えない。メンバーレコードは、トークンから決まる本人しか書き換えられない（8.2）。
2. 送る位置は、8.3の手元の既読の位置と、自分が送った最後の追記の版の大きい方とする。返事を送った人は、それより前を読んだものとみなし、相手に「未読」と出さない。一方、手元の未読の判定には自分が送ったことを使わない（行き違いで届いた他人の追記の未読を消さないため）。
3. 端末は、最後に送ったメンバーレコードの内容（名前・公開鍵・知らせた位置）の目印を持ち、目印が変わったときだけ送り直す。既読にしてから送るまでには短い遅延を置き、確認の間隔より短くは送らない。
4. 受け取った端末は、自分の最後の追記（送信済みで、取り消していないもの）の版以上まで読んだ他のメンバーを数え、その追記の下に、相手が一人なら「既読」、二人以上なら「既読 n」と表示し、名前の一覧を補助表示にする。メンバーレコードを送っていない人は数えない。
5. 利用者は「既読を相手に知らせる」をプロフィール単位で切り替えられる（端末間同期で運ぶ）。オフにすると位置を含めずにメンバーレコードを送り直す。オフでも他のメンバーの既読は見られる。
6. 同じ人の複数の端末は同じメンバーとして扱われる。手元の既読の位置は端末間同期で大きい方にそろうため、知らせる位置もそろう。

**English:**

1. Each member puts "the revision of the last note read" into the member record of 8.2 (display name and public key encrypted with the content key). The server sees only when and how large the member record was updated, not how far the member has read. Only the member determined by the token can rewrite its member record (8.2).
2. The position sent is the larger of the local read position of 8.3 and the revision of the member's own last sent note. A member who replies is treated as having read everything before the reply, so others do not see it as unread. The local unread calculation, however, does not use one's own sending (so notes from others that crossed in transit stay unread).
3. The device keeps a mark of the content of the last member record it sent (name, public key, position) and resends only when the mark changes. Sending follows a short delay after marking read and is never more frequent than the check interval.
4. A receiving device counts the other members who have read up to at least the revision of its own last note (sent and not retracted), and shows below that note "read" if there is one other member, or "read n" for two or more, with the list of names as supplementary display. Members who have not sent a member record are not counted.
5. Users can switch "let others see when I have read" per profile (carried by device sync). When off, the member record is resent without the position. Others' receipts remain visible when it is off.
6. The same person's multiple devices are treated as the same member. Because the local read position converges to the larger value through device sync, the position sent converges too.

### 8.6 メンバーを外す・招待の停止 / Removing members and suspending the invite

**日本語：**

1. 作成者は、共有ごとのメンバーの一覧（名前、作成者の印、公開鍵の指紋）から、参加者を外せる。端末は確認を求めてから、サーバーにメンバーIDを指定して外すよう求める。サーバーはトークンから作成者であることを確かめ、その参加者の状態を「外した」にし、共有の版を進める。
2. 外された参加者のトークンでは、サーバーは取得も書き込みも拒否する。その人の端末は、拒否を受けると、手元の内容と追記を本文に書き戻した普通のカードにする（7.4の終了と同じ扱い）。
3. 共有の状態には、今いるメンバーのIDの一覧を含める。受け取った端末は、一覧にないメンバーのメンバーレコードを、既読の数（8.5）などに数えない。
4. 作成者は、招待リンクでの参加を止められる。止めている間、サーバーは招待トークンでの取得（プレビュー）と参加を拒否する。今いるメンバーのトークンには影響しない。招待を止めているかどうかは、作成者にだけ返す。
5. 外された人は過去の内容鍵を知っているため、招待リンクを持っていれば、招待を止めない限り、別のメンバーとして参加し直せる。端末はこのことを外す前に案内する。内容鍵は取り替えない。

**English:**

1. From the per-share member list (name, creator mark, public-key fingerprint), the creator can remove a participant. The device asks for confirmation and then asks the server to remove the member ID. The server confirms from the token that the caller is the creator, marks the participant "removed", and advances the share revision.
2. The server rejects both reads and writes with a removed participant's token. On rejection, that person's device turns the card into an ordinary card with the local content and notes written back into the body (the same handling as ending in 7.4).
3. The share state includes the list of current member IDs. Receiving devices do not count member records of members missing from the list, for example in read counts (8.5).
4. The creator can stop joining through the invite link. While stopped, the server rejects both preview reads and joining with the invite token. Current members' tokens are unaffected. Whether the invite is stopped is returned only to the creator.
5. A removed person knows the past content key, so with the invite link they can rejoin as a different member unless the invite is stopped. The device explains this before removal. The content key is not replaced.

### 8.7 以前のやり取りの読み戻し / Restoring earlier conversations

**日本語：**

1. 共有が終わると、各端末はチャットの発言を `> 名前：本文` の引用の並びとして本文の末尾に書き戻す（7.4）。発言の区切りは `>` だけの行とし、発言の中の空行は `> ` として区切りと区別する。
2. この本文のカードを再び「チャット」として共有するとき、端末は本文の末尾の引用の並びを読み取り、本文の残りを話題に、発言の並び（名前と本文）を「以前のやり取り」として、本文と一緒に内容鍵で暗号化して送る。読み取れない形なら、本文をそのまま話題にする。暗号文の大きさの上限に収まるよう、古い発言から省く。
3. 受け取った端末は、以前のやり取りを新しいやり取りの上に区別して（薄く、件数を添えて）表示する。自分の表示名と同じ名前の発言は自分の側に置く。以前のやり取りには署名がなく、名前は元の本文に書かれていたとおりである。
4. 再び共有を終えると、以前のやり取り、今回のやり取りの順に引用として書き戻すため、共有と終了を繰り返してもやり取りが続く。

**English:**

1. When sharing ends, each device writes chat messages back to the end of the body as a sequence of `> name: text` quotations (7.4). Messages are separated by lines consisting of `>` only; blank lines inside a message become `> ` and are distinguished from separators.
2. When a card with such a body is shared again as "chat", the device reads the trailing quotation sequence and sends the rest of the body as the topic and the message sequence (names and texts) as "earlier conversation", encrypted with the content key together with the body. If the format cannot be read, the body is used as the topic as is. The oldest messages are dropped to fit the ciphertext size limit.
3. Receiving devices show the earlier conversation above the new one, visually distinguished (faded, with a count). Messages whose name equals the viewer's display name are placed on the viewer's side. The earlier conversation is not signed; the names are as written in the original body.
4. Ending the share again writes back the earlier conversation followed by the current one as quotations, so the conversation continues across repeated sharing and ending.

### 8.8 即時の合図 / Immediate hints

**日本語：**

1. 端末は、画面が前面にあり共有中のカードがあるとき、共有IDとトークンの一覧を本文に入れてサーバーに接続を張ったままにする（`fetch` の読み込みストリーム。ヘッダーと本文を付けられない `EventSource` は使わない）。応答は1行1つのJSONである。
2. 最初の行で、サーバーはトークンを確かめた共有ごとの今の版と、終了・拒否された共有の一覧を返す。招待トークンや一致しないトークンの共有には以後も合図しない。端末は手元の版より進んでいる共有、終わっている共有があれば、通常の差分取得を行う（接続していない間の取りこぼしを埋める）。
3. サーバーは、共有の版を進めるすべての書き込みのあと（トランザクションの確定後）に、その共有を開いている接続へ「共有IDと版」だけを送る。共有が終わったときは「終わった」とだけ送る。中身、送り主、変更の種類は送らない。
4. 端末は合図の版が手元の版より新しいときだけ、短い遅延（例：150ms）の後に通常の差分取得（7.2の暗号文の取得と復号）を行い、続けて届いた合図をまとめる。暗号の仕組みは変えない。
5. サーバーは、合図がない間も一定の間隔（例：25秒）で空行を送り、途中の機器に接続を切られないようにする。また一定の時間（例：30分）で接続を区切り、端末にトークンを示して繋ぎ直させる。応答には中継機器に溜めさせない指示（例：`X-Accel-Buffering: no`）を付ける。
6. 端末は、共有の増減やトークンの変化で繋ぎ直す。切れたら間隔を倍々に空けて（例：1秒から60秒まで）繋ぎ直し、短時間で閉じられた接続も失敗として扱う。繋がっている間は定期的な確認の間隔を延ばし（例：5秒から20秒）、繋がらない間は短い間隔に戻す。
7. 1つの接続元からの同時接続の数を制限する（例：4本、アプリと中継の両方）。外されたメンバーの接続にも、外した直後の合図（版だけ）は届き、その端末は差分取得で拒否を受けてカードを終わらせる。

**English:**

1. While the page is in the foreground and shared cards exist, the device keeps a connection open to the server with the list of share IDs and tokens in the body (a `fetch` read stream; `EventSource` is not used because it cannot carry headers or a body). The response is one JSON object per line.
2. In the first line, the server returns the current revision of each share whose token checked out and the list of ended or refused shares. Shares with invite tokens or mismatched tokens receive no hints afterwards. If any share is ahead of the local revision or has ended, the device performs the normal difference fetch (filling anything missed while disconnected).
3. After every write that advances a share's revision (after the transaction commits), the server sends only "share ID and revision" to the connections that have that share open. When a share ends, it sends only "ended". It sends no content, sender, or kind of change.
4. Only when a hint's revision is newer than the local one does the device perform the normal difference fetch (fetching and decrypting ciphertext as in 7.2) after a short delay (for example 150 ms), coalescing hints that arrive in a row. The encryption scheme is unchanged.
5. While there are no hints, the server sends blank lines at an interval (for example 25 s) so intermediaries do not drop the connection. It also ends the connection after a period (for example 30 minutes) so the device reconnects and presents its tokens again. The response carries an instruction not to buffer at intermediaries (for example `X-Accel-Buffering: no`).
6. The device reconnects when shares are added or removed or tokens change. After a disconnect it waits with doubling intervals (for example from 1 s up to 60 s), treating connections closed very soon as failures. While connected it lengthens the periodic check interval (for example from 5 s to 20 s) and returns to the short interval while disconnected.
7. The number of simultaneous connections from one source is limited (for example 4, both in the application and the intermediary). A removed member's connection still receives the hint (revision only) right after removal; that device is then refused on the difference fetch and ends the card.

### 8.9 端末で復号するプッシュ通知 / Push notifications decrypted on the device

**日本語：**

1. 利用者は、チャット付箋ごと・端末ごとにプッシュ通知を有効にする（既定はオフ）。端末は通知の許可を得てから、サーバーの公開鍵（VAPID）でブラウザのプッシュを購読し、購読（配送業者の宛先URLと、受け取る端末の暗号化用の公開鍵・認証用の秘密）を、共有のトークンを示してサーバーに登録する。サーバーは購読を共有とメンバーに結び付けて保存する。どの共有で受け取るかは端末の中だけに持ち、端末間同期では運ばない。
2. サーバーは、追記が加わったとき（トランザクションの確定後）、書いたメンバー以外の購読に向けて「共有IDと版」だけの中身を作り、Web Pushの暗号化（受け取る端末の公開鍵との鍵共有による aes128gcm）で、その端末だけが読めるようにして配送業者へ渡す。配送業者を、同じ共有の届いていない通知を置き換える指定（共有IDを使う）と、有効期限を付けて呼ぶ。
3. 8.8の接続を張るとき、端末は自分のプッシュの宛先を添える。その宛先の端末が同じ共有の接続を開いている（画面で見ている）間は、サーバーはその宛先にプッシュを送らない。
4. 端末のService Workerは、届いた共有IDで端末内の記憶領域から内容鍵・トークン・カードを読み、届いた版の追記だけを通常の取得で取り、復号して署名を確かめ（8.2）、自分の追記と取り消した追記を除いた最新の追記を「名前：本文の冒頭」（複数なら件数を添える）として表示する。題はカードのタイトルで、同じ共有の通知は一つにまとめる。運営者にも配送業者にも本文と名前は渡らない。
5. 鍵がない・取得できない・本文を出さない設定のときは、中身のない通知（例：「新しいメッセージがあります」）を表示する（プッシュには必ず通知を出す、という配送側の決まりに合わせる）。本文を出さない設定はプロフィール単位で、端末間同期で運ぶ。
6. サーバーは、決まった配送業者のhttpsの宛先だけを受け付け（任意のURLに送らせない）、配送業者が購読の消滅を返したもの、外したメンバー・抜けたメンバー・終わった共有の購読を消す。1つの共有・1人あたりの購読の数に上限を置く。サーバーの署名鍵は初回起動時に作って保存し、連絡先には個人のアドレスでなくサービスのURLを使う。
7. 通知を押すと、開いているアプリを前に出してそのカードに移る。開いていなければ、共有IDを付けたURLでアプリを開き、そのカードに移る。

**English:**

1. Users enable push notifications per chat note and per device (off by default). After obtaining notification permission, the device subscribes to browser push with the server's public key (VAPID) and registers the subscription (the push service's endpoint URL and the receiving device's encryption public key and authentication secret) with the server, presenting the share token. The server stores the subscription tied to the share and member. Which shares a device receives is kept only on the device and is not carried by device sync.
2. When a note is added (after the transaction commits), the server builds a payload of only "share ID and revision" for each subscription of members other than the writer, encrypts it with Web Push encryption (aes128gcm with a key agreed against the receiving device's public key) so only that device can read it, and hands it to the push service, with an instruction to replace undelivered notifications of the same share (using the share ID) and an expiry.
3. When opening the connection of 8.8, the device adds its own push endpoint. While the device with that endpoint has the same share's connection open (is viewing it), the server does not send push to that endpoint.
4. The device's Service Worker uses the received share ID to read the content key, token, and card from on-device storage, fetches only the notes at the received revision through the normal fetch, decrypts them and checks signatures (8.2), and shows the latest note other than its own and retracted ones as "name: start of text" (with a count if several). The title is the card's title, and notifications of the same share are merged into one. Neither the operator nor the push service receives the text or names.
5. If the key is missing, the fetch fails, or the hide-text setting is on, a content-free notification (for example "new message") is shown, following the delivery-side rule that every push must show a notification. The hide-text setting is per profile and carried by device sync.
6. The server accepts only https endpoints of known push services (it cannot be made to send to arbitrary URLs), and deletes subscriptions the push service reports as gone and those of removed or departed members and ended shares. Subscriptions per share and per member are capped. The server's signing key is created and stored at first start, and the contact given is the service URL rather than a personal address.
7. Tapping a notification brings the open app to the front and moves to the card. If none is open, the app is opened with a URL carrying the share ID and moves to the card.

### 8.10 古い追記の読み込み / Loading older notes

**日本語：**

1. 初めて取り込むとき、サーバーは版の新しい順に一定数（例：1,000件）までの追記を返し、省いた件数を添える。取り消した追記は取り消しの時点で版が進むため、新しい側に入る。
2. 端末はチャットの先頭に省いた件数と読み込みの操作を出す。利用者が求めると、端末は手元にある追記の最小の版を示し、それより前の追記を新しい方から一定数（例：300件）まで求める。
3. サーバーは、その追記と、返した追記の最小の版より後のイベントを返す。リアクションは対象の追記より後に付くため、これで読み込んだ追記へのリアクションがそろう。さらに古い追記の残りの数も返す。作成者と参加者のトークンだけが使え、招待トークンでは使えない。
4. 端末は、普段の取得と同じ復号と署名の確認（8.2・8.4）を行い、手元の一覧に時刻順に加える。読み込んだ追記は既読の位置より前なので未読に数えない。一覧の上に加えても読んでいた位置が動かないよう、加えた高さだけスクロールの位置をずらす。
5. サーバーに渡るのは、どの版より前を求めたかだけである。

**English:**

1. On the first fetch, the server returns up to a number of notes (for example 1,000) in descending revision order, with the count of omitted notes. A retracted note's revision advances when it is retracted, so it falls on the newer side.
2. The device shows the omitted count and a load control at the top of the chat. When the user asks, the device presents the smallest revision among its local notes and requests up to a number of earlier notes (for example 300), newest first.
3. The server returns those notes and the events after the smallest revision returned. Because reactions are made after their target note, this completes the reactions to the loaded notes. It also returns how many older notes remain. Only creator and participant tokens can use it, not the invite token.
4. The device decrypts and checks signatures as in normal fetches (8.2, 8.4) and adds the notes to its local list in time order. Loaded notes precede the read position and are not counted as unread. So that the reading position does not move when notes are added above, the scroll position is shifted by the added height.
5. The server learns only before which revision notes were requested.

## 9. 実施形態D：アカウント不要の端末間同期（実装） / Embodiment D: account-less device sync (implemented)

### 9.1 鍵とレコード / Keys and records

**日本語：**

1. 同期を始める端末が、同期スペースID（128bit）と同期鍵（256bit）を作る。同期鍵からHKDFで暗号化用の鍵とレコードID用の鍵を導く。
2. 文書を「メタ情報・カード一枚・つながり一本・共有の資格情報一件・端末名」のレコードに分ける。レコードIDは、平文のキー（例：カードID）にレコードID用の鍵でHMACをかけた値の先頭128bitで、サーバーにはカードIDも見えない。
3. レコードの平文を一定の単位（例：256バイト）まで埋めてから、AES-256-GCM で暗号化する。追加認証データに同期スペースIDとレコードIDを入れる。
4. サーバーはレコードごとに版を持ち、送られた確認済みの版が今の版と違えば受け付けずに今の値を返す（楽観的な同時実行制御）。

**English:**

1. The device starting sync creates a sync-space ID (128 bits) and a sync key (256 bits). An encryption key and a record-ID key are derived from the sync key with HKDF.
2. The document is split into records: metadata, one card, one link, one share credential, and a device name. A record ID is the first 128 bits of an HMAC of the plaintext key (for example a card ID) under the record-ID key, so the server cannot see even card IDs.
3. Record plaintext is padded to a fixed unit (for example 256 bytes) and encrypted with AES-256-GCM, with the sync-space ID and record ID as additional authenticated data.
4. The server keeps a revision per record; if the confirmed revision sent by a device differs from the current one, the write is refused and the current value returned (optimistic concurrency).

### 9.2 端末をつなぐ / Pairing devices

**日本語：** 発行する端末が一回限りの秘密を作り、そのハッシュだけをサーバーに登録する。つなぐリンクは `/d/<同期スペースID>#p=<秘密>.<同期鍵>` で、断片はサーバーに送られない。リンクは短い期限（例：10分）で一回だけ使え、使われたら発行した端末に知らせる。リンクは端末の中で二次元コードにもする。端末の一覧から、紛失した端末のトークンを無効にできる。

**English:** The issuing device creates a one-time secret and registers only its hash with the server. The pairing link is `/d/<syncSpaceId>#p=<secret>.<syncKey>`, and the fragment is not sent to the server. The link expires quickly (for example ten minutes), can be used once, and its use is reported to the issuing device. The link is also rendered as a two-dimensional code on the device. A lost device's token can be revoked from the device list.

### 9.3 端末側のマージ / Merging on the device

**日本語：**

1. 各端末は、レコードごとに「最後にサーバーと一致した値（base）」を保存し、手元の値との差を未送信の変更とする。
2. 届いたレコードを、base・手元・相手の三方向でマージする。カード本文が両方で変わったときは手元の本文を別の「競合の控え」カードとして残し、どちらの内容も失わない。本文以外の項目は更新時刻の新しい方を採る。編集は削除に勝つ。
3. 共有の資格情報もレコードとして運ぶため、どの端末からでもカードの共有を続けられる。共有の項目のうち、共有サーバーから取れるもの（版の進み具合・参加人数・送信済みの追記・メンバー）は運ばず、各端末で取り直す。既読の位置は二台の大きい方を採る。チャットの表示名は更新時刻の新しい方を採る。
4. 送信の前に文書を保存し、マージの後は文書を保存してから base を保存する。途中で止まっても、次回の差分計算で回復できる。
5. 形式の版：カードに項目を足すと、その項目を知らない古いアプリは、受け取ったカードを知っている項目だけで組み直し、更新時刻を変えないまま送り返してしまう。受け取った新しいアプリは、相手がその項目を消したと解釈し、手書きや画像などが失われる。これを防ぐため、同期の要求にカードの形式の版を付け、サーバーは今の版より古い（版を付けない）要求を、内容を見ずに断る（HTTP 426）。断られたアプリは読み直しを案内する。カードに項目を足すたびに版を上げる（手書きの用紙を加えた版で3）。項目の中の項目（手書きの用紙など）を足すときも上げる。古いアプリは手書きを組み直すときに知らない中の項目も落とすため。サーバーは暗号文を読めないが、版の比較だけで古いアプリによる上書きを止められる。
6. 欠けた項目の復元：届いたカードと手元のカードのどちらについても、更新時刻が確認済みの値（base）と同じなのに base にある項目が欠けていれば、そのカードは編集されていないものとして、欠けた項目を base の値で埋めてからマージする。本当に項目を外した場合は編集によって更新時刻が進むため、埋め戻さない。送信の前にも手元の文書に同じ処理をし、古いアプリから更新した端末が欠けた値を送らないようにする。

**English:**

1. Each device stores, per record, "the last value known to match the server (base)", and the difference from the local value is the unsent change.
2. Incoming records are merged three ways: base, local, and remote. When a card's text changed on both sides, the local text is kept as a separate "conflict copy" card so neither is lost. Other fields take the side with the newer update time. An edit beats a deletion.
3. Share credentials are carried as records, so sharing can continue from any device. Share fields obtainable from the share server (revision progress, participant count, sent notes, members) are not carried; each device fetches them again. The read position takes the larger of two devices; the chat display name takes the newer.
4. The document is saved before sending; after merging, the document is saved before the base. If interrupted, the next difference computation recovers.
5. Format version: when a field is added to cards, an older app that does not know it rebuilds received cards from the fields it knows and sends them back without changing the update time. A newer app receiving that interprets it as the other side having removed the field, and handwriting, images, and the like are lost. To prevent this, sync requests carry the card format version, and the server refuses requests older than the current version (or without one) without looking at the content (HTTP 426). A refused app asks the user to reload. The version is raised whenever a field is added to cards (3 as of the handwriting paper). It is also raised when a field is added inside a field (such as the handwriting paper), because older apps drop unknown inner fields when rebuilding the handwriting. The server cannot read the ciphertexts, yet comparing versions alone stops outdated apps from overwriting.
6. Restoring dropped fields: for both incoming and local cards, if the update time equals that of the confirmed value (base) but a field present in base is missing, the card is treated as unedited and the missing fields are filled from base before merging. When a field is really removed, editing advances the update time, so it is not filled back. The same is applied to the local document before sending, so a device updated from an outdated app does not send the missing values.

### 9.4 画像の本体の同期 / Syncing image data

**日本語：**

1. 画像の本体は、カードのレコードとは別の暗号文としてサーバーに置く。同期鍵からHKDFで画像用の鍵を導き、AES-256-GCMで暗号化する。追加認証データに同期スペースIDと画像のサーバー上の名前を入れる。平文は画像の形式（JPEG・PNG・WebP）を表す1バイトと画像のバイト列。
2. 画像のサーバー上の名前は、レコードIDの鍵による `img:` と画像IDのHMACの先頭128bitとする。サーバーには画像IDも、どのカードの画像かも見えない。同じ画像は同じ名前になるので、送り直してもサーバーは重ねて置かない（冪等）。
3. 送るのは画像を持つ端末が自動で行う。文字の同期が成功するたびに、同期しているカードが参照していて、手元にあり、サーバーにあると分かっていない画像を送り、送れた画像を端末に覚える。途中で失敗しても送れた分は覚え、次の同期で残りだけを送る。画像の送受信の失敗は文字の同期を止めない。
4. 受け取りは、手元にない画像を表示するときに取りに行き、復号して端末の画像のストアに保存する（以後は通信しない）。画面に入る少し前に取りに行き、同時に取りに行く数を絞る。端末ごとの設定で「押したときだけ読み込む」に切り替えられ、そのときは場所だけを示し、集中モードの読み込みのボタンで取りに行く。サーバーになかった画像は、次の同期の後にもう一度試す。
5. サーバーは中身を読めないため、消すかどうかは端末が決める。同期しているどのカードも参照しなくなってから一定時間（7日）たった画像を、端末がサーバーから消す。参照されなくなった時刻は端末が覚え、その間にまた参照されれば数え直す。取り消しやほかの端末の編集で参照が戻ることがあるため、すぐには消さない。
6. 1枚の暗号文の上限（1,000,000バイト）を超える画像は、送る分だけ段階的に小さく描き直し（長辺1,400px・1,200px・1,000px）、端末の画像はそのまま残す。それでも超えるものは送らずに覚え、知らせる。同期スペースごとに合計の大きさと枚数の上限を設け、達したら送るのを止めて知らせる。
7. 新しい端末がまとめて画像を取りに来ても文字の同期が回数制限にかからないよう、画像のAPIの回数制限はほかのAPIと別に数える。

**English:**

1. Image data is stored on the server as ciphertexts separate from card records. An image key is derived from the sync key with HKDF, and data is encrypted with AES-256-GCM, with the sync-space ID and the image's server-side name as additional authenticated data. The plaintext is one byte for the image format (JPEG, PNG, or WebP) followed by the image bytes.
2. An image's server-side name is the first 128 bits of an HMAC, under the record-ID key, of `img:` plus the image ID. The server sees neither the image ID nor which card the image belongs to. The same image always gets the same name, so resending does not store it twice (idempotent).
3. The device holding an image sends it automatically. After each successful text sync, it sends images that synced cards reference, that are present locally, and that are not known to be on the server, and remembers those sent. If sending fails partway, what was sent is remembered and only the rest is sent at the next sync. Failures in image transfer do not stop text sync.
4. A device fetches an image it lacks when the image is about to be displayed, decrypts it, and saves it in its image store (no further traffic). It fetches slightly before the image enters the screen and limits how many are fetched at once. A per-device setting switches to "load only when pressed": only the placeholder is shown, and a load button in focus mode fetches the images. An image not found on the server is tried again after the next sync.
5. Because the server cannot read the content, devices decide what to delete. A device deletes from the server an image that no synced card has referenced for a set time (7 days). The device remembers when the image stopped being referenced and restarts the count if it is referenced again. Deletion is delayed because undo or edits on other devices can bring a reference back.
6. An image whose ciphertext would exceed the per-image limit (1,000,000 bytes) is re-encoded smaller in steps for sending only (long side 1,400px, 1,200px, 1,000px), leaving the device's image unchanged. One still too large is not sent, is remembered, and the user is told. Each sync space has limits on total size and count; when reached, sending stops and the user is told.
7. So that a new device fetching many images at once does not push text sync over the rate limit, the image API's rate limit is counted separately from other APIs.

## 10. 実施形態E：無限のボードの表示（実装） / Embodiment E: displaying an unbounded board (implemented)

**日本語：**

1. カードを持つ層に `translate(tx, ty) scale(s)` をかけ、拡大率を一定の範囲（例：20〜200%）に制限する。座標は負の値も含めて一定の上限（例：±1,000,000）まで置ける。
2. ホイールは移動、修飾キー付きのホイールとピンチは拡大縮小、空白のドラッグは移動とする。移動のあとのクリックはカードに届けない。
3. カードが一定数（例：150枚）を超えたら、表示範囲の外にあるカードを描かない。
4. 縮図（ミニマップ）は全体の範囲と今の表示範囲を描き、押した・引いた位置へ移る。引いている間は縮図の範囲を固定し、枠の動きで縮図が伸び縮みしないようにする。未読のある付箋に点を出す。
5. 背景（方眼・ドット・横罫・無地・画像）を端末ごとに選べる。方眼などは表示の拡大率と移動に合わせて間隔と位置を変える。画像は端末の中で縮小してから保存し、サーバーに送らない。
6. 大きさを決めていないカードは本文の高さに上限を設け、本文をカードの中でスクロールさせる。カードの角のつまみ（またはキーボード）で幅と高さを決められ、決めた大きさは文書に記録する。ボードの上でのホイールは、スクロールできる本文の上では本文のスクロールを優先する。

**English:**

1. The card layer is transformed with `translate(tx, ty) scale(s)`, with the scale limited to a range (for example 20–200%). Coordinates, including negative ones, can reach a limit (for example ±1,000,000).
2. The wheel pans, the wheel with a modifier key and pinch zoom, and dragging blank space pans. A click after panning is not delivered to cards.
3. Above a number of cards (for example 150), cards outside the visible range are not drawn.
4. The overview (minimap) draws the whole extent and the current view and moves to where it is pressed or dragged. While dragging, the overview's extent is frozen so it does not resize with the frame. Notes with unread messages get a dot.
5. Backgrounds (grid, dots, ruled lines, plain, image) are chosen per device. Grids and similar patterns change spacing and position with zoom and pan. Images are downscaled on the device before saving and are not sent to the server.
6. Cards without a set size cap the height of their body and scroll the body inside the card. A grip at the card's corner (or the keyboard) sets width and height, which are recorded in the document. Over a scrollable body, the wheel scrolls the body before panning the board.

## 11. 実施形態F：拡張の提案 / Embodiment F: proposed extensions

**日本語：** v1.0で提案した拡張（相手に見える既読、即時の合図、プッシュ通知、古い追記の読み込み）と、その後に加えた拡張は、v1.6までにすべて実装・本番配信し、実施形態Cの8.4〜8.10に記載した。v1.8で、次の提案を加える。

**English:** The extensions proposed in v1.0 (read receipts visible to others, immediate hints, push notifications, loading older notes) and those added later have all been implemented and deployed by v1.6 and are described in 8.4–8.10 of Embodiment C. This edition adds the following proposal.

### 11.1 子孫ごとの共有（提案） / Sharing with descendants (proposed)

**日本語：**

1. 共有したカードの子孫を、同じ内容鍵で暗号化して同じ共有に含める。受け取った側でも親の下に子として並ぶ。子カードを共有したときは、その子と子孫だけを含め、親は含めない。各子孫は共有の中の要素として、親のIDと順序キーを暗号化して持つ。
2. 子を増やす・移す・本文を変えるのは作成者だけとする。受け取った側は追記やチャットで参加する。
3. 共有を始める前からある子孫も含め、確認の画面で枚数を示す。
4. 共有中のカードの下に新しく作った子は、作った時点で共有に加わる。共有されている子に印を付ける。
5. ほかのカードを共有中のカードの下へ移すと、移したカードと子孫が共有に加わる。今まで見せていなかったメモが一つの操作で相手に見えるようになるため、移す前に、何枚が何人に見えるようになるかを示して確認する。共有ごとに確認を省く選択を設けてもよい。
6. 共有中のカードの下から外へ移すと、そのカードと子孫は共有から外れ、相手の表示から消える。相手がすでに見た内容や相手の端末に残ったものは消せない。
7. 子孫の中に別に共有しているカードがあれば、そのカードは自分の共有のまま独立させ、親の共有に含めない。一つのカードを二つの共有に入れないことで、編集できる人を一意に保つ。
8. 受け取った側が自分のカードを受け取ったカードの下へ移しても共有せず、その端末だけの子として印なしで置く。

**English:**

1. A shared card's descendants are encrypted with the same content key and included in the same share. On the receiving side they appear as children under the parent. When a child card is shared, only it and its descendants are included, not its parent. Each descendant is an element in the share and carries its parent ID and order key in encrypted form.
2. Only the creator adds, moves, or edits children; receivers take part through notes or chat.
3. Descendants that existed before sharing are included, and the confirmation screen shows how many.
4. A child newly created under a shared card joins the share when it is created. Shared children are marked.
5. Moving another card under a shared card adds it and its descendants to the share. Because one operation makes previously private notes visible to others, the move is confirmed first, showing how many cards become visible to how many people. A per-share option to skip the confirmation may be offered.
6. Moving a card out from under a shared card removes it and its descendants from the share and from others' views. Content others have already seen or that remains on their devices cannot be erased.
7. A descendant that is shared separately stays in its own share and is not included in the parent's share. Keeping a card in at most one share keeps who can edit it unambiguous.
8. When a receiver moves their own card under a received card, it is not shared; it is placed as a child on that device only, without the mark.

## 12. 検証 / Verification

**日本語：** 次を自動テスト（メモリ上のSQLiteと本物のAPIを使う結合テストを含む）とブラウザ二つでの確認、本番のAPIでの往復で確かめた。

- 共有：権限の強制、DBに平文・内容鍵・招待トークンが残らないこと、共有の終了後に取得・更新できないこと、冪等キーでの再送。
- チャット：三人のやり取りが全員に同じ名前・順番で届くこと、作成者の名義をかたった追記と署名と異なる本文の追記が「確認できない送信者」になること、署名のない古い追記が区分で表示されること、DBに名前と本文の平文が残らないこと、初回の取り込みの件数の上限。
- 未読：既読の位置より新しい他人の追記だけを数えること、自分の追記と送信待ちを数えないこと、端末間同期で既読の位置が大きい方になること、画面に表示すると既読になりタイトル・バッジ・縮図の点が消えること、付箋が画面外のときだけ通知が出ること。
- リアクションと取り消し（v1.1）：リアクションが全員に同じ数で届き付け外しできること、他人の名義のリアクションと署名の後で書き換えたリアクションが表示されないこと、取り消すとDBの暗号文が消え全員の表示から本文とリアクションが消えること、他人の追記は取り消せず送信待ちから捨てられること、古いクライアントに取り消した追記が返らないこと、二台から送った同じリアクションが一回だけ記録されること。
- 相手に見える既読（v1.2）：読んだ位置がメンバーレコードで相手に届くこと、位置が変わらなければ送り直さないこと、返事を送るとそれより前を読んだと知らせること、知らせない設定では位置を送らず相手の既読は見られること、ブラウザ二つで相手が読むと自分の最後の追記の下に「既読」が出ること。
- メンバーを外す・招待の停止・以前のやり取り（v1.3）：外したメンバーは取得も書き込みも拒否され、残るメンバーの一覧から消えること、参加者は人を外せないこと、招待を止めると参加できず戻すと参加できること、ブラウザ二つで外された側のカードが普通のカードに戻ること、書き戻した引用をチャットとして共有し直すと発言（空行を含む）が以前のやり取りとして相手に届き、再び終えると同じ本文に戻ること。
- 即時の合図（v1.4）：版が進むと共有IDと版だけが届き中身を含まないこと、作成者が終えると「終わった」が届くこと、招待トークンや違うトークンの共有には合図しないこと、外したメンバーは合図の後の取得で拒否されること、1つの接続元からの接続は4本までで切断すると空くこと、ブラウザ二つで相手の送ったメッセージが約0.2秒で表示されること、本番の中継を通しても最初の行が溜められずに届くこと。
- プッシュ通知（v1.5）：暗号化した中身を、サーバーと別に書いた受け取る側の復号で戻せ、別の端末の鍵では読めないこと、同じ中身でも毎回違う暗号文になること、VAPIDの署名が公開鍵で確かめられること、決まった配送業者以外の宛先を受け付けないこと、書いた人以外の購読にだけ共有IDと版を送り本文を含まないこと、接続を開いている端末には送らないこと、消滅を返された購読・外したメンバーと終わった共有の購読が消えること、Service Workerの処理が端末の鍵で復号して「名前：本文」を作り自分の追記を除くこと、本文を出さない設定と知らない共有では中身のない通知になること。本番で鍵の表と公開鍵の配布、Service Workerの配信を確かめた。実機（配送業者を通した受信）でも、通知が届くことを確かめた。
- 古い追記の読み込み（v1.6）：初めの取り込みで省いた追記を古い方へ数回に分けて読み込め、残りの数が正しく減ること、古い追記へのリアクションと取り消しがそろうこと、送り主の確認が通ること、招待トークンでは読めないこと、ブラウザで読み込みの操作から古い追記が戻ること。
- 集中モード（v1.7）：チャット付箋と普通のカードを集中モードで開けること、広い画面では中央に開いて周りが暗くなり、狭い画面では画面いっぱいに近い大きさになること、Escで編集だけを終え、もう一度で閉じること、再読み込みの後も同じカードが集中モードで開き、チャットの入力欄に入力できること。
- OUTLINEの移動・書き方・削除（v1.8）：行の上側・下側・真ん中に落とすと前・後・子の末尾に入り、子のある行の下側では最初の子になること、子孫ごと移って座標が変わらないこと、自分と子孫には落とせず同じ位置では何もしないこと、つまみの矢印キーで元の並びに戻せること、アウトライナー式でEnterが次の項目を作り、空の項目のEnterで上の階層へ、Backspaceで削除して前の項目へ移ること、メモ式ではEnterで本文へ移ること、子のある項目の削除で確認が出ること。
- 保留の印・手書き・画像（v1.10）：保留の印と手書きと画像の参照が保存・読み直し・端末間同期のマージで保たれ、壊れた手書きや画像の参照があってもカードごとは捨てないこと、同じ内容を書き込んでも文書が変わらないこと、点の数と画像の枚数の上限、ペンを使った後は指で書かないこと、画像が再読み込みの後も表示され、説明の入力・並べ替え・取り外しができること、手元にない画像が「この端末にない画像」と表示されること、JSONの書き出しに画像が含まれ、参照していない画像と画像でない data URL を読み込まないこと。
- 形式の版（v1.11）：版を付けない同期の要求をサーバーが426で断り、今の版の要求は受け付けること、更新時刻が同じまま手書きと画像が欠けて届いたカードで手書きと画像が保たれること、更新時刻が進んだ取り外しは反映されること、手元の文書で欠けた項目が確認済みの値から戻ること。
- ペンと空の新しいカード（v1.12）：ペンの接触の開始で既定の動作が取り消され、指の接触では取り消されないこと、作ったばかりの空のカードでメニューを開いてもカードが残り、集中モードで手書きを付けて閉じると残り、何も付けずに閉じると消えること。
- 手書きの用紙（v1.13）：既定の方眼のときは用紙を保存せず、ほかの用紙は保存・読み直しで残り、知らない用紙は方眼に戻ること、4種類の用紙の切り替えと、ボードでの表示、再読み込みの後も用紙が残ること、形式の版2の同期の要求をサーバーが断ること。
- 開いていた画面（v1.14）：OUTLINEを開いたまま読み直すとOUTLINEで開き、THINKに戻すとTHINKを覚えること。
- 画像の本体の同期（v1.15）：暗号化した画像が戻せ、別の名前や書き換えた暗号文では戻せないこと、サーバー上の名前に画像IDが現れないこと、参照されていて手元にある画像だけを一度だけ送ること、参照されなくなって7日たった画像だけを消し、その前に参照が戻れば数え直すこと、大きすぎる画像を小さく描き直して送り、描き直せなければ送らずに覚えること、合計の上限で止まること、途中で失敗しても送れた分を覚え次は残りだけを送ること、ほかの端末が送った画像を取ってきて保存すること、サーバーが他人の同期スペースの画像を返さず上限を守ること。二つのブラウザで、一方が付けた画像が他方で表示されること、押したときだけ読み込む設定で場所だけが示され、ボタンで読み込まれること。
- 同期：二台での双方向の反映、両方での本文の変更が競合の控えとして残ること、外した端末が同期できないこと、DBに平文がないこと。

**English:** The following were verified by automated tests (including integration tests with in-memory SQLite and the real API), manual checks in two browsers, and a round trip against the production API:

- Sharing: enforcement of permissions; no plaintext, content key, or invite token in the database; no fetch or update after ending; retries with idempotency keys.
- Chat: three members' messages reach everyone with the same names and order; notes claiming the creator's identity and notes whose text differs from the signed text are shown as from an "unverifiable sender"; unsigned old notes are shown by category; no plaintext names or texts in the database; the cap on the first fetch.
- Unread: only others' notes newer than the read position are counted; own and pending notes are not; device sync takes the larger read position; displaying the note marks it read and clears the title, badge, and minimap dot; notifications appear only when the note is off screen.
- Reactions and retraction (v1.1): reactions reach everyone with the same counts and can be added and removed; reactions claiming another member and reactions altered after signing are not shown; retracting deletes the ciphertext in the database and removes the text and reactions from everyone's display; others' notes cannot be retracted and such operations are dropped from the outbox; older clients do not receive retracted notes; the same reaction sent from two devices is recorded once.
- Read receipts visible to others (v1.2): the read position reaches others through the member record; it is not resent when unchanged; replying reports everything before the reply as read; with the setting off the position is not sent while others' receipts remain visible; in two browsers, "read" appears below one's last note when the other member reads it.
- Member removal, invite suspension, and earlier conversations (v1.3): a removed member is refused reads and writes and disappears from the remaining member list; participants cannot remove others; with the invite stopped no one can join, and joining works again when it is restored; in two browsers, the removed side's card becomes an ordinary card; re-sharing a written-back quotation as chat delivers its messages (including blank lines) to others as earlier conversation, and ending again yields the same body.
- Immediate hints (v1.4): when the revision advances, only the share ID and revision arrive, without content; "ended" arrives when the creator ends the share; shares with invite or mismatched tokens get no hints; a removed member is refused on the fetch after the hint; one source can open at most 4 connections and a slot frees when one is closed; in two browsers, a message sent by the other member appears in about 0.2 s; through the production intermediary, the first line arrives without buffering.
- Push notifications (v1.5): encrypted payloads are recovered by a receiver-side decryption written separately from the server and cannot be read with another device's key; the same payload yields different ciphertext each time; the VAPID signature verifies with the public key; endpoints outside known push services are refused; only subscriptions of members other than the writer receive share ID and revision, without text; devices with the connection open receive nothing; subscriptions reported gone, of removed members, and of ended shares are deleted; the Service Worker logic decrypts with on-device keys to build "name: text" and excludes its own notes; the hide-text setting and unknown shares produce a content-free notification. In production, the key table, public-key endpoint, and Service Worker delivery were checked. Reception on a real device through a push service was also confirmed.
- Loading older notes (v1.6): notes omitted from the first fetch load toward older ones in several steps with the remaining count decreasing correctly; reactions and retractions on older notes line up; sender checks pass; the invite token cannot read them; in a browser, the load control brings older notes back.
- Focus mode (v1.7): chat notes and ordinary cards open in focus mode; on wide screens it opens centred with the surroundings dimmed, and on narrow screens it nearly fills the screen; Escape ends editing first and closes on a second press; after reloading, the same card opens in focus mode again and the chat input accepts text.
- Outline moves, writing styles, and deletion (v1.8): dropping on the upper, lower, or middle part of a row places the item before, after, or as the last child, and below a row with children as its first child; descendants move along and coordinates do not change; dropping on oneself or descendants is refused and the current position does nothing; the grip's arrow keys restore the original order; in outliner style Enter creates the next item, Enter on an empty item moves it up a level and Backspace removes it and moves to the previous item; in memo style Enter moves to the body; deleting an item with children asks for confirmation.
- Hold marks, handwriting, and images (v1.10): hold marks, handwriting, and image references survive saving, reloading, and device-sync merging; broken handwriting or image references do not discard the card; writing the same content does not change the document; the limits on points and images; after pen use, fingers do not draw; images show after reload and their description, order, and removal can be edited; an image missing on the device is shown as such; JSON export includes images, and unreferenced images and non-image data URLs are not imported.
- Format version (v1.11): the server refuses sync requests without a version with 426 and accepts requests with the current version; a card arriving with the same update time but without handwriting and images keeps them; a removal with an advanced update time is applied; fields missing in the local document are restored from the confirmed value.
- Pen and blank new cards (v1.12): the default action is cancelled at the start of a pen touch and not for a finger touch; opening the menu on a just-created blank card keeps the card; it stays after handwriting is added in focus mode and is removed when focus mode closes with nothing added.
- Handwriting paper (v1.13): the default grid is not stored, other papers survive saving and reloading, unknown papers fall back to grid; switching among the four papers, display on the board, and the paper surviving a reload; the server refuses sync requests with format version 2.
- Open view (v1.14): reloading with OUTLINE open opens OUTLINE, and switching back to THINK is remembered.
- Image data sync (v1.15): an encrypted image decrypts, and fails to decrypt under another name or when the ciphertext is altered; image IDs do not appear in server-side names; only referenced, locally present images are sent, and only once; only images unreferenced for 7 days are deleted, with the count restarting if referenced again; oversized images are re-encoded smaller and sent, or remembered and not sent if that fails; sending stops at the total limit; after a partial failure what was sent is remembered and only the rest is sent; images sent by another device are fetched and saved; the server does not return images of another sync space and enforces limits. In two browsers, an image attached in one is shown in the other, and with load-only-when-pressed only the placeholder is shown until the button loads it.
- Sync: changes flow both ways between two devices; text changed on both sides is kept as a conflict copy; a removed device can no longer sync; no plaintext in the database.

## 13. 限界と公開記録 / Limitations and publication record

**日本語：** ウェブアプリの端末間暗号化は、配信されるJavaScriptが正しいことを前提とする。共有リンクは内容鍵そのものを含み、リンクを持つ人は読める。共有をやめても、参加者の端末に残る内容と鍵は消せない。内容鍵は共有の間変わらず、前方秘匿性はない。サーバーには接続元のIPアドレス、ID、暗号文の大きさ・件数・時刻が見える。端末内の保存は暗号化しない。端末間同期した画像について、サーバーには暗号文の数・大きさ・時刻と、どの端末がいつ置いた・取りに来たかが見える。どのカードも参照しなくなった画像は7日の間サーバーに残る。表示名は本人確認ではなく、署名が示すのは同じ鍵の持ち主が書いたことである。取り消しは、すでに読んだ人の端末や画面に残った内容を消せない。既読は、相手の端末がその追記を画面に表示したこと（または返事を送ったこと）を示すだけで、内容を理解したことは示さない。既読を知らせない設定でも、メンバーレコードの更新や追記の送信の時刻はサーバーに見える。メンバーを外しても、その人が手元に持つ内容と内容鍵は消せず、招待を止めなければ招待リンクで参加し直せる。サーバーには、誰がいつ外されたか、招待を止めているかが見える。以前のやり取りの名前は署名で確かめられない。即時の合図の接続により、サーバーにはどの共有をいつからいつまで開いていたかが見える。プッシュ通知を有効にすると、サーバーには購読した共有とメンバーと配送業者の宛先が、配送業者には通知の時刻と回数が分かる。本文を出す設定では、ロック画面や端末の通知履歴に名前と本文が表示・保存される。取り消しの印には署名がなく、サーバーは追記を取り消したように見せかけられるが、サーバーはもともと追記を届けないこともできるため、新しい弱さではない。

**English:** End-to-end encryption in a web application assumes the delivered JavaScript is correct. A share link contains the content key itself, so anyone holding it can read. Ending a share cannot erase content and keys remaining on participants' devices. The content key does not change during a share, so there is no forward secrecy. The server can see client IP addresses, IDs, and the size, count, and timing of ciphertexts. On-device storage is not encrypted. For images synced between devices, the server can see the number, size, and timing of ciphertexts and which device stored or fetched them when. An image no card references stays on the server for 7 days. Display names are not identity verification; a signature shows only that the holder of the same key wrote the note. Retraction cannot erase content already shown on or stored by readers' devices. A read receipt shows only that the other device displayed the note (or that its user replied), not that the content was understood. Even with receipts off, the server can see when member records are updated and notes are sent. Removing a member cannot erase the content and content key they hold, and unless the invite is stopped they can rejoin with the invite link. The server can see who was removed when and whether the invite is stopped. Names in an earlier conversation cannot be verified by signatures. Through the immediate-hint connection, the server can see which shares were open and from when to when. With push enabled, the server learns the subscribed shares, members, and push endpoints, and the push service learns the timing and number of notifications. With text shown, names and text appear on lock screens and are kept in the device's notification history. The retraction mark is not signed, so the server could make a note appear retracted; since the server can already withhold notes, this is not a new weakness.

**日本語：** 公開する場合は、ログイン不要で公衆が読める場所に本版を掲載し、実際の公開日時、コミットID、公開版のSHA-256を記録する。SHA-256は内容の同一性確認に使えるが、単独では公開日時の証明にならない。公開記録は掲載後の別コミットで追記するため、その後のファイルのSHA-256は掲載時の値と一致しない。

**English:** When published, this edition is posted at a publicly readable location without login, recording the actual release time, commit ID, and SHA-256 of the released file. SHA-256 checks content identity but does not alone prove publication time. The release record is added in a separate commit after posting, so the file's SHA-256 afterwards does not match the value at posting.

**日本語：** v1.0は2026-12-08 16:06:19 JSTに掲載した（commit 751747b）。公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 751747b時点の値と一致しない。

**English:** v1.0 was posted at 2026-12-08 16:06:19 JST (commit 751747b). The release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 751747b.

**日本語：** v1.1は2026-12-08 16:24:35 JSTに掲載した（commit 8c417eb）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 8c417eb時点の値と一致しない。

**English:** v1.1 was posted at 2026-12-08 16:24:35 JST (commit 8c417eb). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 8c417eb.

**日本語：** v1.2は2026-12-08 16:34:56 JSTに掲載した（commit 9f931fe）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 9f931fe時点の値と一致しない。

**English:** v1.2 was posted at 2026-12-08 16:34:56 JST (commit 9f931fe). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 9f931fe.

**日本語：** v1.3は2026-12-08 16:54:52 JSTに掲載した（commit ed70ee5）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit ed70ee5時点の値と一致しない。

**English:** v1.3 was posted at 2026-12-08 16:54:52 JST (commit ed70ee5). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit ed70ee5.

**日本語：** v1.4は2026-12-08 17:05:32 JSTに掲載した（commit 3ef903b）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 3ef903b時点の値と一致しない。

**English:** v1.4 was posted at 2026-12-08 17:05:32 JST (commit 3ef903b). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 3ef903b.

**日本語：** v1.5は2026-12-08 17:21:58 JSTに掲載した（commit 93bda1e）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 93bda1e時点の値と一致しない。

**English:** v1.5 was posted at 2026-12-08 17:21:58 JST (commit 93bda1e). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 93bda1e.

**日本語：** v1.6は2026-12-08 17:30:43 JSTに掲載した（commit 671c49b）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 671c49b時点の値と一致しない。

**English:** v1.6 was posted at 2026-12-08 17:30:43 JST (commit 671c49b). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 671c49b.

**日本語：** v1.7は2026-12-08 21:00:47 JSTに掲載した（commit 092929a）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 092929a時点の値と一致しない。

**English:** v1.7 was posted at 2026-12-08 21:00:47 JST (commit 092929a). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 092929a.

**日本語：** v1.8は2026-12-08 21:25:07 JSTに掲載した（commit 1379d62）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 1379d62時点の値と一致しない。

**English:** v1.8 was posted at 2026-12-08 21:25:07 JST (commit 1379d62). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 1379d62.

**日本語：** v1.10は2026-12-08 22:04:12 JSTに掲載した（commit f84fe58）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit f84fe58時点の値と一致しない。

**English:** v1.10 was posted at 2026-12-08 22:04:12 JST (commit f84fe58). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit f84fe58.

**日本語：** v1.11は2026-12-08 22:29:28 JSTに掲載した（commit e17f8fb）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit e17f8fb時点の値と一致しない。

**English:** v1.11 was posted at 2026-12-08 22:29:28 JST (commit e17f8fb). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit e17f8fb.

**日本語：** v1.12は2026-12-08 22:37:55 JSTに掲載した（commit 0ce4749）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 0ce4749時点の値と一致しない。

**English:** v1.12 was posted at 2026-12-08 22:37:55 JST (commit 0ce4749). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 0ce4749.

**日本語：** v1.13は2026-12-08 22:50:46 JSTに掲載した（commit e5ed9be）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit e5ed9be時点の値と一致しない。

**English:** v1.13 was posted at 2026-12-08 22:50:46 JST (commit e5ed9be). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit e5ed9be.

**日本語：** v1.14は2026-12-08 22:56:49 JSTに掲載した（commit 22890fc）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit 22890fc時点の値と一致しない。

**English:** v1.14 was posted at 2026-12-08 22:56:49 JST (commit 22890fc). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit 22890fc.

**日本語：** v1.15は2026-12-09 09:03:50 JSTに掲載した（commit c5c8f68）。これまでと同じく、公開記録は後の別コミットで追記したため、現在のファイルのSHA-256は表のcommit c5c8f68時点の値と一致しない。

**English:** v1.15 was posted at 2026-12-09 09:03:50 JST (commit c5c8f68). As before, the release record was added in a later, separate commit, so the SHA-256 of the current file does not match the value recorded for commit c5c8f68.

| 記録項目 / Record field | v1.0 | v1.1 | v1.2 | v1.3 | v1.4 | v1.5 | v1.6 | v1.7 | v1.8 | v1.10 | v1.11 | v1.12 | v1.13 | v1.14 | v1.15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 公開日時 / Public release time | 2026-12-08 16:06:19 JST | 2026-12-08 16:24:35 JST | 2026-12-08 16:34:56 JST | 2026-12-08 16:54:52 JST | 2026-12-08 17:05:32 JST | 2026-12-08 17:21:58 JST | 2026-12-08 17:30:43 JST | 2026-12-08 21:00:47 JST | 2026-12-08 21:25:07 JST | 2026-12-08 22:04:12 JST | 2026-12-08 22:29:28 JST | 2026-12-08 22:37:55 JST | 2026-12-08 22:50:46 JST | 2026-12-08 22:56:49 JST | 2026-12-09 09:03:50 JST |
| コミット / Commit | 751747b6f24b2bcddaa7d8daa05520282d81a9f2 | 8c417eb8e8c1313a62aae87e1c9ad27e8412c188 | 9f931fef6151ee15ef0035a1ab79f6ee8398396f | ed70ee55853997e7bf0a6244ebbf1b6a6c2a5fc6 | 3ef903b9efde7187bd5af2cf85f52229aee44df3 | 93bda1e73e722c44457a8b5f7303ccb4731274eb | 671c49b211be5db08650a81ccef5ab28d7f33a13 | 092929a918e519fd371d781fc0366ca68cc1d9fa | 1379d62610c7485ee36a68b10e46a33c38dccf1e | f84fe5881538ac9cad1f3b8f1515f84a98e7d239 | e17f8fb78eb27362de0a00f39c5837d2e7c612a1 | 0ce4749842420a56fc76d1563a94ecae7390c4b9 | e5ed9bef34f53caa9060c3ab3edf5db194b1da46 | 22890fca2628dce68c17d8c1e090f3aecd6ace95 | c5c8f686ebbd08507227a35741b37769feba2663 |
| 公開URL / Public URL | https://github.com/tarp-tokyo/spec/blob/751747b6f24b2bcddaa7d8daa05520282d81a9f2/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/8c417eb8e8c1313a62aae87e1c9ad27e8412c188/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/9f931fef6151ee15ef0035a1ab79f6ee8398396f/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/ed70ee55853997e7bf0a6244ebbf1b6a6c2a5fc6/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/3ef903b9efde7187bd5af2cf85f52229aee44df3/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/93bda1e73e722c44457a8b5f7303ccb4731274eb/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/671c49b211be5db08650a81ccef5ab28d7f33a13/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/092929a918e519fd371d781fc0366ca68cc1d9fa/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/1379d62610c7485ee36a68b10e46a33c38dccf1e/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/f84fe5881538ac9cad1f3b8f1515f84a98e7d239/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/e17f8fb78eb27362de0a00f39c5837d2e7c612a1/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/0ce4749842420a56fc76d1563a94ecae7390c4b9/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/e5ed9bef34f53caa9060c3ab3edf5db194b1da46/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/22890fca2628dce68c17d8c1e090f3aecd6ace95/tarp-memo.md | https://github.com/tarp-tokyo/spec/blob/c5c8f686ebbd08507227a35741b37769feba2663/tarp-memo.md |
| SHA-256 | 979e048b90008170153a9ca53cb7b5390bd125797badc42bea68a2a5d0fa9731（commit 751747b時点の本文 / text as of commit 751747b） | 7567fa4d8ce65d5bf6975b25afa976ddb4ffc1cdd6a38f33cea4bd3ff1fc53bb（commit 8c417eb時点の本文 / text as of commit 8c417eb） | 5c684b2a65c2a71bf78711f0aefd540296a76621622b0bc8fd708dabdad89c4d（commit 9f931fe時点の本文 / text as of commit 9f931fe） | 75bcac683843f486444ffc794d1cf9099c8effd2f2b906be4327f57c5ef85561（commit ed70ee5時点の本文 / text as of commit ed70ee5） | a3d38a00e63493d9b9c8544b06ce002efd9ab6e58b430e92d7c15d4a655aebd3（commit 3ef903b時点の本文 / text as of commit 3ef903b） | eb39a7a740cbabd28b2d2815087fd5c1ec9a456a1eaabd22cda5b90dde025594（commit 93bda1e時点の本文 / text as of commit 93bda1e） | 7c314cd9cc43513ed01ff6a9be9417b7a17b4d9c6dab752972a21990dd7f84f0（commit 671c49b時点の本文 / text as of commit 671c49b） | 50d9c4b6230d5301a1b83b890d54808bd3c635c24bf8964ebf132a4ab53af337（commit 092929a時点の本文 / text as of commit 092929a） | 245f97e7fadcfd9e27ffacceffb82b690026059a2d09a046203e325a7608c0f4（commit 1379d62時点の本文 / text as of commit 1379d62） | e4e46657d543cf6f51f5188c17219c423c6531a3ac6da2a93286d72f7365ed84（commit f84fe58時点の本文 / text as of commit f84fe58） | 2c8ebe03820be18ff9784984708a6059f44f90cc13eed7e7cdc798266b81ca8f（commit e17f8fb時点の本文 / text as of commit e17f8fb） | 4aef0605ca51c72fda09b95c4e6e5c69fcfd7b6a200ff7ed6f5e9a7257a790c1（commit 0ce4749時点の本文 / text as of commit 0ce4749） | d3a7d7977452f502ba93544e26f73395e9e0ce61d2b83f2f8696a9bd6b88f4b6（commit e5ed9be時点の本文 / text as of commit e5ed9be） | 80c434c24d87d3c28b4c02903f40f871e3c260d9b28872c53f52416d0a8509f5（commit 22890fc時点の本文 / text as of commit 22890fc） | b25bc6fa1ab3ed2b6294e5e750e6b31f7460e82b1edff61835a5735c753005bd（commit c5c8f68時点の本文 / text as of commit c5c8f68） |
| 公開者 / Publisher | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo | tarp.tokyo |
| 文書ライセンス / Document license | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License | TARP Tools License |

## 14. ライセンスと知的財産 / License and intellectual property

**日本語：** 本書およびTARP Memoの独自部分には、TARP Tools Licenseを指定する。具体的な適用条件は[利用規約](https://tools.tarp.tokyo/terms/)を参照する。React、Vite、Hono、zod、fractional-indexing、uqr その他の第三者ソフトウェアにはそれぞれのライセンスが適用され、本指定はそれらの条件を上書きしない。

**English:** This document and the original portions of TARP Memo are designated under the TARP Tools License; consult the [terms](https://tools.tarp.tokyo/terms/) for applicable conditions. React, Vite, Hono, zod, fractional-indexing, uqr, and other third-party software remain subject to their respective licenses; this designation does not override those terms.

## 15. 変更履歴 / Revision history

| Version | Preparation date | Changes / 変更 |
|---|---|---|
| 1.15 | 2026-12-08 | 実施形態Dに9.4（画像の本体の同期）を追加して実装済みとし、実施形態Aの10・検証・限界を更新 / Added 9.4 (syncing image data) to Embodiment D as implemented, and updated item 10 of Embodiment A, verification, and limitations |
| 1.14 | 2026-12-08 | 実施形態Aの1に、開いていた画面を端末の設定として保存し読み直しで復元することを追記して実装済みとし、検証に追記 / Added to item 1 of Embodiment A that the open view is stored as a device setting and restored on reload, as implemented, and extended verification |
| 1.13 | 2026-12-08 | 実施形態Aの9（手書き）に用紙の選択を追記し、実施形態Dの9.3の5（形式の版）に版3と中の項目の扱いを追記して実装済みとし、検証に追記 / Added paper choice to item 9 (handwriting) of Embodiment A and version 3 and inner fields to item 5 (format version) of 9.3 in Embodiment D as implemented, and extended verification |
| 1.12 | 2026-12-08 | 実施形態Aの9（手書き）にペンの接触でスクロールさせない扱いを追記し、11（空の新しいカードへの付け足し）を追加して実装済みとし、検証に追記 / Added pen-touch handling that prevents scrolling to item 9 (handwriting) and item 11 (adding to blank new cards) to Embodiment A as implemented, and extended verification |
| 1.11 | 2026-12-08 | 実施形態Dの9.3に5（形式の版による古いアプリの同期の拒否）と6（欠けた項目の復元）を追加して実装済みとし、検証に追記 / Added items 5 (refusing sync from outdated apps by format version) and 6 (restoring dropped fields) to 9.3 of Embodiment D as implemented, and extended verification |
| 1.10 | 2026-12-08 | 実施形態Aに8（保留の印）・9（手書き）・10（画像）を追加して実装済みとし、データモデル・限界・検証に追記。1.9は公開していない / Added items 8 (hold mark), 9 (handwriting) and 10 (images) to Embodiment A as implemented, and extended the data model, limitations, and verification. 1.9 was not published |
| 1.8 | 2026-12-08 | 実施形態Aに6（OUTLINEのドラッグ＆ドロップ）と7（書き方の選択と削除）を追加して実装済みとし、実施形態Fに11.1（子孫ごとの共有）を提案として追加。検証に追記 / Added items 6 (outline drag and drop) and 7 (writing styles and deletion) to Embodiment A as implemented, added 11.1 (sharing with descendants) to Embodiment F as a proposal, and extended verification |
| 1.7 | 2026-12-08 | 実施形態Aに5（1枚のカードを中央に大きく開き、開いているカードを端末に覚える集中モード）を追加して実装済みとし、検証に追記 / Added item 5 to Embodiment A (focus mode, which opens one card large in the centre and remembers the open card on the device) as implemented, and extended verification |
| 1.6 | 2026-12-08 | 実施形態Cに8.10（版の範囲で古い追記とその後のイベントを読み込む）を追加して実装済みとし、実施形態Fの提案がなくなったことを記載。プッシュ通知の実機での受信の確認を検証に追記 / Added 8.10 to Embodiment C (loading older notes and the events after them by revision range) as implemented and noted that no proposals remain in Embodiment F; added confirmation of push reception on a real device to verification |
| 1.5 | 2026-12-08 | 実施形態Cに8.9（版だけを暗号化して送り、端末のService Workerが復号して表示するプッシュ通知）を追加して実装済みとし、実施形態Fから外す。検証と限界を追記 / Added 8.9 to Embodiment C (push notifications that send only an encrypted revision and are decrypted and shown by the device's Service Worker) as implemented and removed it from Embodiment F; extended verification and limitations |
| 1.4 | 2026-12-08 | 実施形態Cに8.8（共有IDと版だけを流す即時の合図）を追加して実装済みとし、実施形態Fから外す。検証と限界を追記 / Added 8.8 to Embodiment C (immediate hints carrying only share ID and revision) as implemented and removed it from Embodiment F; extended verification and limitations |
| 1.3 | 2026-12-08 | 実施形態Cに8.6（作成者によるメンバーの除外と招待の停止）と8.7（書き戻した引用を以前のやり取りとして読み戻す）を追加し、8.1に吹き出しの形、実施形態Eにカードの大きさと本文のスクロールを追記。検証と限界を追記 / Added 8.6 (member removal and invite suspension by the creator) and 8.7 (restoring written-back quotations as earlier conversation) to Embodiment C, the balloon shape to 8.1, and card size with in-card scrolling to Embodiment E; extended verification and limitations |
| 1.2 | 2026-12-08 | 実施形態Cに8.5（暗号化したメンバーレコードで知らせる既読、返事による既読、知らせない設定）を追加して実装済みとし、実施形態Fから外す。検証と限界を追記 / Added 8.5 to Embodiment C (read receipts via encrypted member records, replying as reading, opt-out) as implemented and removed it from Embodiment F; extended verification and limitations |
| 1.1 | 2026-12-08 | 実施形態Cに8.4（署名付きリアクションと、サーバーで暗号文を消す取り消し）を追加して実装済みとし、実施形態Fから外す。検証と限界を追記 / Added 8.4 to Embodiment C (signed reactions, and retraction that deletes ciphertext on the server) as implemented and removed them from Embodiment F; extended verification and limitations |
| 1.0 | 2026-12-08 | 日英併記の防衛公開の初版。実施形態A〜E（実装）とF（提案）、検証、限界 / First bilingual defensive publication: Embodiments A–E (implemented) and F (proposed), verification, and limitations |
