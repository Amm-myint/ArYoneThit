<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#17324d">
  <meta name="format-detection" content="telephone=no">
  <title>အာရုဏ်သစ် | ဘောင်ချာ</title>

  <style>
    @import url("https://fonts.googleapis.com/css2?family=Noto+Sans+Myanmar:wght@400;500;600;700&display=swap");

    :root {
      --navy: #17324d;
      --gold: #d89b37;
      --paper: #ffffff;
      --page: #edf1f5;
      --ink: #263442;
      --muted: #687887;
      --line: #d8e0e7;
      --pale-gold: #fff8e9;
      --green: #16845b;
      --red: #c44747;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 18px;
      color: var(--ink);
      background: var(--page);
      font-family: "Pyidaungsu", "Noto Sans Myanmar", sans-serif;
      line-height: 1.55;
      -webkit-print-color-adjust: exact;
      print-color-adjust: exact;
    }

    button,
    input {
      font: inherit;
    }

    .toolbar {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin: 0 auto 12px;
    }

    .button {
      border: 0;
      border-radius: 8px;
      padding: 9px 16px;
      color: #fff;
      font-size: 10pt;
      font-weight: 600;
      cursor: pointer;
    }

    .button-add {
      background: var(--green);
    }

    .button-print {
      background: var(--navy);
    }

    .mobile-help {
      max-width: 520px;
      margin: 0 auto 12px;
      color: var(--muted);
      text-align: center;
      font-size: 9pt;
    }

    .sheet {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      width: 148mm;
      min-height: 210mm;
      margin: 0 auto;
      padding: 9mm 10mm;
      background: var(--paper);
      box-shadow: 0 8px 28px rgb(23 50 77 / 12%);
    }

    .header {
      padding-bottom: 10px;
      margin-bottom: 12px;
      text-align: center;
      border-bottom: 2px solid var(--navy);
    }

    .blessing-top {
      margin-bottom: 4px;
      color: var(--gold);
      font-size: 8.5pt;
      font-weight: 600;
    }

    .brand-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin: 3px 0;
    }

    .shop-logo {
      width: 58px;
      height: 58px;
      flex: 0 0 auto;
      object-fit: contain;
    }

    .shop-title {
      margin: 0;
      color: var(--navy);
      font-size: 23pt;
      font-weight: 700;
      line-height: 1.25;
    }

    .shop-subtitle {
      margin-top: 3px;
      font-size: 10pt;
      font-weight: 600;
    }

    .shop-contact {
      margin-top: 3px;
      color: var(--muted);
      font-size: 8.5pt;
    }

    .editable-text {
      padding: 0 2px;
      border-bottom: 1px dashed transparent;
      outline: none;
    }

    .editable-text:focus {
      background: #fff3d5;
      border-bottom-color: var(--gold);
    }

    .info-section {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      padding: 8px 10px;
      margin-bottom: 12px;
      background: var(--pale-gold);
      border: 1px solid #f1dfb5;
      border-radius: 7px;
      font-size: 9pt;
    }

    .info-col p {
      margin: 2px 0;
    }

    .info-right {
      text-align: right;
    }

    .info-label {
      color: var(--navy);
      font-weight: 700;
    }

    .table-container {
      flex-grow: 1;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      table-layout: fixed;
    }

    thead th {
      padding: 7px 5px;
      color: #fff;
      background: var(--navy);
      border: 1px solid var(--navy);
      font-size: 9pt;
      font-weight: 700;
    }

    tbody tr:nth-child(even) {
      background: #f7f9fb;
    }

    tbody td {
      position: relative;
      padding: 5px;
      border: 1px solid var(--line);
      vertical-align: middle;
      font-size: 9pt;
    }

    .col-no {
      width: 8%;
      text-align: center;
    }

    .col-desc {
      width: 44%;
      text-align: left;
    }

    .col-qty {
      width: 12%;
      text-align: center;
    }

    .col-price {
      width: 17%;
      text-align: right;
    }

    .col-amount {
      width: 19%;
      text-align: right;
      font-weight: 600;
    }

    .tbl-input {
      width: 100%;
      padding: 2px;
      color: var(--ink);
      background: transparent;
      border: 0;
      outline: 0;
      font-size: 9pt;
    }

    .tbl-input:focus {
      background: #fff3d5;
      box-shadow: 0 1px 0 var(--gold);
    }

    .input-center {
      text-align: center;
    }

    .input-right {
      text-align: right;
    }

    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      margin: 0;
      -webkit-appearance: none;
    }

    input[type="number"] {
      -moz-appearance: textfield;
    }

    .delete-button {
      position: absolute;
      top: 50%;
      right: -19px;
      display: none;
      width: 17px;
      height: 17px;
      padding: 0;
      color: #fff;
      background: var(--red);
      border: 0;
      border-radius: 50%;
      font-size: 10px;
      line-height: 17px;
      cursor: pointer;
      transform: translateY(-50%);
    }

    tbody tr:hover .delete-button,
    .delete-button:focus {
      display: block;
    }

    .summary-wrapper {
      display: flex;
      justify-content: flex-end;
      margin-top: 10px;
    }

    .summary-table {
      width: 58%;
    }

    .summary-table td {
      padding: 7px 9px;
      border: 1px solid var(--line);
    }

    .grand-total-row td {
      color: var(--navy);
      background: var(--pale-gold);
      border-top: 2px solid var(--navy);
      border-bottom: 2px solid var(--navy);
      font-size: 11pt;
      font-weight: 700;
    }

    .summary-value {
      text-align: right;
      white-space: nowrap;
    }

    .footer {
      margin-top: 16px;
    }

    .note-box {
      padding-top: 7px;
      color: var(--muted);
      border-top: 1px solid var(--line);
      text-align: center;
      font-size: 8pt;
    }

    .blessing-bottom {
      margin-top: 3px;
      color: var(--navy);
      font-size: 8.5pt;
      font-weight: 700;
    }

    @page {
      size: A5 portrait;
      margin: 6mm;
    }

    @media print {
      html,
      body {
        width: auto;
        min-width: 0;
        margin: 0;
        padding: 0;
        background: #fff;
      }

      body {
        font-size: 9pt;
      }

      .sheet {
        display: block;
        width: 100%;
        min-height: 198mm;
        height: auto;
        margin: 0;
        padding: 0;
        overflow: visible;
        box-shadow: none;
      }

      .table-container,
      table {
        width: 100%;
        break-inside: auto;
      }

      thead {
        display: table-header-group;
      }

      tr,
      .summary-wrapper,
      .footer {
        break-inside: avoid;
        page-break-inside: avoid;
      }

      input,
      [contenteditable="true"] {
        color: #111 !important;
        -webkit-text-fill-color: #111;
      }

      .no-print,
      .delete-button {
        display: none !important;
      }
    }

    @media screen and (max-width: 600px) {
      body {
        padding: 10px;
      }

      .toolbar {
        position: sticky;
        top: 0;
        z-index: 5;
        padding: 8px 0;
        background: var(--page);
      }

      .button {
        flex: 1;
        padding: 10px 8px;
        font-size: 9pt;
      }

      .sheet {
        width: 100%;
        min-height: auto;
        padding: 22px 16px;
      }

      .info-section {
        gap: 6px;
        font-size: 8pt;
      }

      .shop-title {
        font-size: 20pt;
      }

      .shop-logo {
        width: 48px;
        height: 48px;
      }

      .table-container {
        overflow-x: auto;
        -webkit-overflow-scrolling: touch;
      }

      table:not(.summary-table) {
        min-width: 460px;
      }

      .delete-button {
        right: 0;
        z-index: 1;
      }
    }
  </style>
</head>

<body>
  <nav class="toolbar no-print" aria-label="ဘောင်ချာ လုပ်ဆောင်ချက်များ">
    <button class="button button-add" type="button" onclick="addRow()">
      + ပစ္စည်းအတန်းသစ် ထည့်မည်
    </button>
    <button class="button button-print" type="button" onclick="window.print()">
      ဖုန်းတွင် Print / PDF သိမ်းရန်
    </button>
  </nav>

  <p class="mobile-help no-print">
    PDF သိမ်းရန် ခလုတ်ကိုနှိပ်ပါ။ ဖုန်း၏ Print မီနူးတွင် “Save as PDF” သို့မဟုတ် “Save to Files” ကိုရွေးပါ။
  </p>

  <main class="sheet">
    <div>
      <header class="header">
        <div class="blessing-top">မင်္ဂလာအပေါင်းနှင့် ပြည့်စုံပါစေ</div>

        <div class="brand-row">
          <img src="logooo.jpg" alt="အာရုဏ်သစ် Logo" class="shop-logo">
          <h1 class="shop-title">အာရုဏ်သစ်</h1>
        </div>

        <div class="shop-subtitle">ဆိုင်ကယ်အပိုပစ္စည်းအရောင်းဆိုင်</div>
        <div class="shop-contact" contenteditable="true">
          62B 18*19 ကြား၊ အောင်မြေသာစံမြို့နယ်၊ မန္တလေးမြို့
        </div>
        <div class="shop-contact" contenteditable="true">
          09401649905 / 09401649949 / 09967825363
        </div>
      </header>

      <section class="info-section" aria-label="ဝယ်သူနှင့် ဘောင်ချာအချက်အလက်">
        <div class="info-col">
          <p>
            <span class="info-label">ဝယ်သူအမည် -</span>
            <span class="editable-text" contenteditable="true"></span>
          </p>
          <p>
            <span class="info-label">ဖုန်းနံပါတ် -</span>
            <span class="editable-text" contenteditable="true"></span>
          </p>
        </div>

        <div class="info-col info-right">
          <p>
            <span class="info-label">ဘောင်ချာအမှတ် -</span>
            <span class="editable-text" contenteditable="true">ANT-0001</span>
          </p>
          <p>
            <span class="info-label">ရက်စွဲ -</span>
            <span class="editable-text" contenteditable="true"></span>
          </p>
        </div>
      </section>

      <section class="table-container" aria-label="ပစ္စည်းစာရင်း">
        <table>
          <thead>
            <tr>
              <th class="col-no">စဉ်</th>
              <th class="col-desc">ပစ္စည်းအမျိုးအမည်</th>
              <th class="col-qty">ခုရေ</th>
              <th class="col-price">နှုန်း (ကျပ်)</th>
              <th class="col-amount">သင့်ငွေ (ကျပ်)</th>
            </tr>
          </thead>

          <tbody id="invoice-body">
            <tr>
              <td class="col-no row-num">1</td>
              <td class="col-desc">
                <input
                  type="text"
                  class="tbl-input"
                  placeholder="ပစ္စည်းအမည် ရိုက်ထည့်ပါ"
                  aria-label="ပစ္စည်းအမည်"
                >
              </td>
              <td class="col-qty">
                <input
                  type="number"
                  class="tbl-input input-center qty-input"
                  value="1"
                  min="0"
                  step="1"
                  aria-label="အရေအတွက်"
                  oninput="calculateTotal()"
                >
              </td>
              <td class="col-price">
                <input
                  type="number"
                  class="tbl-input input-right price-input"
                  value="0"
                  min="0"
                  step="1"
                  aria-label="တစ်ခုနှုန်း"
                  oninput="calculateTotal()"
                >
              </td>
              <td class="col-amount">
                <span class="row-amount">0</span>
                <button
                  class="delete-button no-print"
                  type="button"
                  title="အတန်းဖျက်မည်"
                  aria-label="ဤပစ္စည်းအတန်းကို ဖျက်မည်"
                  onclick="deleteRow(this)"
                >×</button>
              </td>
            </tr>
          </tbody>
        </table>

        <div class="summary-wrapper">
          <table class="summary-table">
            <tbody>
              <tr class="grand-total-row">
                <td>ကျသင့်ငွေ စုစုပေါင်း</td>
                <td class="summary-value" id="grandtotal-val">0 ကျပ်</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </div>

    <footer class="footer">
      <div class="note-box">
        <div class="blessing-bottom">
          ယုံကြည်စွာ အားပေးသည့်အတွက် အထူးကျေးဇူးတင်ရှိပါသည်။
        </div>
      </div>
    </footer>
  </main>

  <script>
    const invoiceBody = document.getElementById("invoice-body");

    function formatNumber(value) {
      return Math.round(value).toLocaleString("en-US");
    }

    function updateRowNumbers() {
      invoiceBody.querySelectorAll("tr").forEach((row, index) => {
        row.querySelector(".row-num").textContent = String(index + 1);
      });
    }

    function addRow() {
      const row = document.createElement("tr");

      row.innerHTML = `
        <td class="col-no row-num"></td>
        <td class="col-desc">
          <input
            type="text"
            class="tbl-input"
            placeholder="ပစ္စည်းအမည် ရိုက်ထည့်ပါ"
            aria-label="ပစ္စည်းအမည်"
          >
        </td>
        <td class="col-qty">
          <input
            type="number"
            class="tbl-input input-center qty-input"
            value="1"
            min="0"
            step="1"
            aria-label="အရေအတွက်"
            oninput="calculateTotal()"
          >
        </td>
        <td class="col-price">
          <input
            type="number"
            class="tbl-input input-right price-input"
            value="0"
            min="0"
            step="1"
            aria-label="တစ်ခုနှုန်း"
            oninput="calculateTotal()"
          >
        </td>
        <td class="col-amount">
          <span class="row-amount">0</span>
          <button
            class="delete-button no-print"
            type="button"
            title="အတန်းဖျက်မည်"
            aria-label="ဤပစ္စည်းအတန်းကို ဖျက်မည်"
            onclick="deleteRow(this)"
          >×</button>
        </td>
      `;

      invoiceBody.appendChild(row);
      updateRowNumbers();
      calculateTotal();
      row.querySelector('input[type="text"]').focus();
    }

    function deleteRow(button) {
      if (invoiceBody.rows.length <= 1) {
        alert("အနည်းဆုံး ပစ္စည်းစာရင်း (၁) ကြောင်း ရှိရပါမည်။");
        return;
      }

      button.closest("tr").remove();
      updateRowNumbers();
      calculateTotal();
    }

    function calculateTotal() {
      let total = 0;

      invoiceBody.querySelectorAll("tr").forEach((row) => {
        const quantity = Number(row.querySelector(".qty-input").value) || 0;
        const price = Number(row.querySelector(".price-input").value) || 0;
        const amount = quantity * price;

        total += amount;
        row.querySelector(".row-amount").textContent = formatNumber(amount);
      });

      document.getElementById("grandtotal-val").textContent =
        `${formatNumber(total)} ကျပ်`;
    }

    calculateTotal();
  </script>
</body>
</html>
