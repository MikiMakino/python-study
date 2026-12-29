.. _study-2026-10-ortools:

10月：OR-Toolsでシフトを作ってみよう
==============================================================

ひろしま勉強会　2026年10月31日

10人のスタッフから、毎日8人に勤務してもらいます。
希望に合うシフトを優先したら、一度も勤務できない人が出るかもしれません。
みんなに勤務の機会を作りたいときは、何を基準にシフトを決めるとよいでしょうか。

.. _study-2026-10-constraints:

今回は、守りたいルール（制約条件）と、できるだけ良くしたいこと（目的関数）を
Pythonで表し、Google OR-Toolsで計画を立てます。
初めての方は準備から、シフトの違いを比べたい方は :ref:`study-2026-10-shifts` から進めてください。

.. _study-2026-10-prep:

1. Google Colabを準備する
--------------------------------------------------------

.. raw:: html

   <div class="resource-actions">
     <a class="resource-button resource-button--primary" href="https://colab.research.google.com/drive/1V2T5-1MsNojjxRFKtKf2QSkJz1gYvmIb" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h10a6 6 0 0 1 6 6v6a4 4 0 0 1-4 4H8a6 6 0 0 1-6-6V8a4 4 0 0 1 4-4Zm0 2a2 2 0 0 0-2 2v6a4 4 0 0 0 4 4h8a2 2 0 0 0 2-2v-6a4 4 0 0 0-4-4H4Zm12 2h2v2h-2V8Z"/></svg>
       <span>Google Colabで準備手順を開く</span>
     </a>
   </div>

Googleアカウントでログインし、自分のGoogleドライブにノートブックのコピーを保存します。
コピーを開いて準備用のセルを上から順に実行し、小さな計算で動作を確認しましょう。

.. _study-2026-10-basics:

2. 予算内でいくつ買えるか考える
--------------------------------------------------------

1個120円の商品を、500円以内でできるだけ多く買います。
買う個数を整数で表し、予算の上限を設定して、個数が最大になる組み合わせを探します。

.. raw:: html

   <div class="resource-actions">
     <a class="resource-button resource-button--primary" href="https://colab.research.google.com/drive/1eGRtnCxLJWmma_K6MsoBiaT7CpV6J13z" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h10a6 6 0 0 1 6 6v6a4 4 0 0 1-4 4H8a6 6 0 0 1-6-6V8a4 4 0 0 1 4-4Zm0 2a2 2 0 0 0-2 2v6a4 4 0 0 0 4 4h8a2 2 0 0 0 2-2v-6a4 4 0 0 0-4-4H4Zm12 2h2v2h-2V8Z"/></svg>
       <span>Google Colabで基本例を開く</span>
     </a>
   </div>

予算を600円に変えると、買える個数はどう変わるでしょうか。
先に予想し、実行結果と比べてみましょう。

.. _study-2026-10-shifts:

3. 同じ勤務候補で2つのシフトを比べる
--------------------------------------------------------

勤務候補はスタッフ10人分、合計440件です。
1日に必要な人数は8人、週の勤務時間の上限は1人20時間です。
条件をそろえ、何を優先するかを変えて結果を比べます。

.. note::

   各実習では、共通の「シフト条件」と、実習に対応する「勤務候補」の
   **2つのCSV** をダウンロードしてください。ファイルを選ぶセルで、2つを一緒にアップロードします。
   練習には配布用のダミーデータを使います。

**共通データ**

.. raw:: html

   <div class="resource-actions">
     <a class="resource-button resource-button--download" href="https://drive.google.com/file/d/1_JukHiqeHauTKhCoH_rq8m_Dc1gkuj7H/view?usp=drive_link" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3a1 1 0 0 1 1 1v9.59l2.3-2.3 1.4 1.42-4.7 4.7-4.7-4.7L9 11.3l2 2V4a1 1 0 0 1 1-1ZM4 19h16v2H4v-2Z"/></svg>
       <span>シフト条件（CSV）をダウンロード</span>
     </a>
   </div>

実習A　勤務の希望を優先する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

勤務候補ごとに希望度が付いています。選んだ候補の希望度の合計が
できるだけ大きくなるようにシフトを作ります。

.. raw:: html

   <div class="resource-actions">
     <a class="resource-button resource-button--download" href="https://drive.google.com/file/d/15w3_Paj5eFSRkd9nSf6t325m1e0zOIt6/view?usp=sharing" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3a1 1 0 0 1 1 1v9.59l2.3-2.3 1.4 1.42-4.7 4.7-4.7-4.7L9 11.3l2 2V4a1 1 0 0 1 1-1ZM4 19h16v2H4v-2Z"/></svg>
       <span>勤務候補・希望度あり（CSV）をダウンロード</span>
     </a>
     <a class="resource-button resource-button--primary" href="https://colab.research.google.com/drive/1C-e3npehE__HbU1-d5El1S-6T5Zh990z" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h10a6 6 0 0 1 6 6v6a4 4 0 0 1-4 4H8a6 6 0 0 1-6-6V8a4 4 0 0 1 4-4Zm0 2a2 2 0 0 0-2 2v6a4 4 0 0 0 4 4h8a2 2 0 0 0 2-2v-6a4 4 0 0 0-4-4H4Zm12 2h2v2h-2V8Z"/></svg>
       <span>実習AをGoogle Colabで開く</span>
     </a>
   </div>

スタッフ別の勤務時間を見てください。勤務が一度も入らなかった人はいますか。

実習B　勤務時間が少ない人を優先する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

今度は希望度の列を外したデータを使います。
月間の勤務時間が最も少ない人の時間をできるだけ増やし、
その条件で最も多い人の時間をできるだけ減らします。

.. raw:: html

   <div class="resource-actions">
     <a class="resource-button resource-button--download" href="https://drive.google.com/file/d/1vMcIcgQXLRkocGr4CFavhQ0vLWfihPwt/view?usp=sharing" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3a1 1 0 0 1 1 1v9.59l2.3-2.3 1.4 1.42-4.7 4.7-4.7-4.7L9 11.3l2 2V4a1 1 0 0 1 1-1ZM4 19h16v2H4v-2Z"/></svg>
       <span>勤務候補・希望度なし（CSV）をダウンロード</span>
     </a>
     <a class="resource-button resource-button--primary" href="https://colab.research.google.com/drive/1Kft6IRgQq_K3o1l02zRaGRBv1-XSjaTG" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h10a6 6 0 0 1 6 6v6a4 4 0 0 1-4 4H8a6 6 0 0 1-6-6V8a4 4 0 0 1 4-4Zm0 2a2 2 0 0 0-2 2v6a4 4 0 0 0 4 4h8a2 2 0 0 0 2-2v-6a4 4 0 0 0-4-4H4Zm12 2h2v2h-2V8Z"/></svg>
       <span>実習BをGoogle Colabで開く</span>
     </a>
   </div>

実習Aと比べて、最も勤務時間が少ない人と多い人の差はどう変わりましたか。

.. tip::

   .. _study-2026-10-fairness:

   2つの結果を見ながら、どちらのシフトを採用したいか、その理由を考えてみましょう。
   希望と勤務機会の両方を大切にするには、どんなルールを加えるとよいでしょうか。

当日の資料
--------------------------------------------------------

.. raw:: html

   <div class="resource-actions">
     <a class="resource-button resource-button--download" href="https://drive.google.com/file/d/181ZleAlemyUfaBEtmUg480gqGcuEZbPt/view?usp=sharing" target="_blank" rel="noopener">
       <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3a1 1 0 0 1 1 1v9.59l2.3-2.3 1.4 1.42-4.7-4.7-4.7-4.7L9 11.3l2 2V4a1 1 0 0 1 1-1ZM4 19h16v2H4v-2Z"/></svg>
       <span>Notebook（.ipynb）をダウンロード</span>
     </a>
     <a class="resource-button resource-button--secondary" href="https://hiroshima-learn.connpass.com/event/408142/" target="_blank" rel="noopener">
       <span>勉強会の開催案内（connpass）</span>
     </a>
   </div>
