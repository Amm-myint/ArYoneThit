<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>အာရုဏ်သစ် - ဆိုင်ကယ်အပိုပစ္စည်းဆိုင် ဘောင်ချာ</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Myanmar:wght@400;600;700&display=swap');

    :root {
      --primary-navy: #1B365D;
      --accent-amber: #D97706;
      --soft-bg: #FFFBEB;
      --border-color: #CBD5E1;
      --text-dark: #1E293B;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Pyidaungsu", "Noto Sans Myanmar", sans-serif;
      background-color: #E2E8F0;
      color: var(--text-dark);
      line-height: 1.55;
      -webkit-print-color-adjust: exact;
      print-color-adjust: exact;
    }

    .toolbar {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-top: 12px;
    }

    .btn {
      border: none;
      padding: 8px 16px;
      font-family: inherit;
      font-size: 9.5pt;
      font-weight: 600;
      border-radius: 5px;
      cursor: pointer;
      color: #FFFFFF;
      transition: opacity 0.2s;
    }

    .btn:hover { opacity: 0.9; }
    .btn-add { background-color: #059669; }
    .btn-print { background-color: var(--primary-navy); }

    .a5-sheet {
      width: 148mm;
      min-height: 210mm;
      margin: 12mm auto;
      padding: 9mm 10mm;
      background-color: #FFFFFF;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    /* ၁။ Header Section with Prominent Logo */
    .header {
      text-align: center;
      border-bottom: 2px solid var(--primary-navy);
      padding-bottom: 8px;
      margin-bottom: 10px;
    }

    .blessing-top {
      font-size: 8.5pt;
      color: var(--accent-amber);
      font-weight: 600;
      margin-bottom: 4px;
    }

    .brand-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin: 2px 0;
    }

    .shop-logo {
      width: 64px;
      height: 64px;
      object-fit: contain;
      flex-shrink: 0;
    }

    .shop-title {
      font-size: 23pt;
      font-weight: 700;
      color: var(--primary-navy);
      line-height: 1.25;
    }

    .shop-subtitle {
      font-size: 10pt;
      font-weight: 600;
      margin-top: 3px;
    }

    .shop-contact {
      font-size: 8.5pt;
      color: #475569;
      margin-top: 3px;
    }

    /* ၂။ Voucher & Customer Info */
    .info-section {
      display: flex;
      justify-content: space-between;
      font-size: 9.5pt;
      margin-bottom: 10px;
      background-color: var(--soft-bg);
      padding: 6px 8px;
      border-radius: 4px;
      border: 1px solid #FDE68A;
    }

    .info-col p { margin-bottom: 3px; }
    .info-col p:last-child { margin-bottom: 0; }
    .info-label { font-weight: 700; color: var(--primary-navy); }
    .info-right { text-align: right; }

    .editable-text {
      outline: none;
      border-bottom: 1px dashed transparent;
      padding: 0 2px;
    }

    .editable-text:focus {
      border-bottom: 1px dashed var(--accent-amber);
      background-color: #FEF3C7;
    }

    /* ၃။ Itemized Table */
    .table-container { flex-grow: 1; }

    table {
      width: 100%;
      border-collapse: collapse;
      table-layout: fixed;
    }

    thead th {
      background-color: var(--primary-navy);
      color: #FFFFFF;
      font-size: 9.5pt;
      font-weight: 700;
      padding: 6px 5px;
      border: 1px solid var(--primary-navy);
    }

    tbody td {
      font-size: 9pt;
      padding: 4px 5px;
      border: 1px solid var(--border-color);
      vertical-align: middle;
      position: relative;
    }

    tbody tr:nth-child(even) { background-color: #F8FAFC; }

    /* ကော်လံအကျယ် အချိုးအစားများ (8% + 44% + 12% + 17% + 19% = 100%) */
    .col-no     { width: 8%;  text-align: center; }
    .col-desc   { width: 44%; text-align: left; }
    .col-qty    { width: 12%; text-align: center; }
    .col-price  { width: 17%; text-align: right; }
    .col-amount { width: 19%; text-align: right; font-weight: 600; }

    .tbl-input {
      width: 100%;
      border: none;
      background: transparent;
      font-family: inherit;
      font-size: 9pt;
      color: var(--text-dark);
      outline: none;
    }

    .tbl-input:focus { background-color: #FEF3C7; }
    .input-center { text-align: center; }
    .input-right  { text-align: right; }

    input[type=number]::-webkit-inner-spin-button,
    input[type=number]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type=number] { -moz-appearance: textfield; }

    .del-btn {
      position: absolute;
      right: -20px;
      top: 50%;
      transform: translateY(-50%);
      background-color: #EF4444;
      color: #FFFFFF;
      border: none;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      font-size: 10px;
      line-height: 16px;
      cursor: pointer;
      display: none;
    }

    tbody tr:hover .del-btn { display: block; }

    /* Summary Box */
    .summary-wrapper {
      display: flex;
      justify-content: flex-end;
      margin-top: 8px;
    }

    .summary-table {
      width: 55%;
      border-collapse: collapse;
    }

    .summary-table td {
      padding: 5px 7px;
      border: 1px solid var(--border-color);
    }

    .grand-total-row td {
      font-size: 11pt;
      font-weight: 700;
      background-color: var(--soft-bg);
      color: var(--primary-navy);
      border-top: 2px solid var(--primary-navy);
      border-bottom: 2px solid var(--primary-navy);
    }

    .summary-label { text-align: left; }
    .summary-value { text-align: right; }

    /* ၄။ Footer Section */
    .footer { margin-top: 14px; }

    .signatures {
      display: flex;
      justify-content: space-between;
      margin-top: 18px;
      margin-bottom: 10px;
      padding: 0 10px;
      font-size: 9pt;
    }

    .sig-box {
      width: 38%;
      text-align: center;
      border-top: 1px dashed #64748B;
      padding-top: 4px;
    }

    .note-box {
      font-size: 8pt;
      color: #475569;
      border-top: 1px solid var(--border-color);
      padding-top: 6px;
      text-align: center;
    }

    .blessing-bottom {
      font-size: 8.5pt;
      font-weight: 700;
      color: var(--primary-navy);
      margin-top: 3px;
    }

    @page {
      size: A5 portrait;
      margin: 0;
    }

    @media print {
      body { background-color: #FFFFFF; }
      .a5-sheet {
        margin: 0;
        box-shadow: none;
        width: 148mm;
        height: 210mm;
      }
      .no-print, .del-btn { display: none !important; }
    }
  </style>
</head>
<body>

  <div class="toolbar no-print">
    <button class="btn btn-add" onclick="addRow()">+ ပစ္စည်းအတန်းသစ် ထည့်မည်</button>
    <button class="btn btn-print" onclick="window.print()">Print / PDF ထုတ်မည်</button>
  </div>

  <div class="a5-sheet">
    <div>
      <!-- ၁။ Header Section -->
      <header class="header">
        <div class="blessing-top">မင်္ဂလာအပေါင်းနှင့် ပြည့်စုံပါစေ</div>
        <div class="brand-row">
          <img src="logooo.jpg" alt="အာရုဏ်သစ် Logo" class="shop-logo">
          <h1 class="shop-title">အာရုဏ်သစ်</h1>
        </div>
        <div class="shop-subtitle">ဆိုင်ကယ်အပိုပစ္စည်းအရောင်းဆိုင်</div>
        <div class="shop-contact" contenteditable="true">62B 18*19 ကြား၊အောင်မြေသာစံမြို့နယ် ၊ မန္တလေးမြို့</div>
        <div class="shop-contact" contenteditable="true">09401649905/09401649949/09967825363</div>
      </header>

      <!-- ၂။ Voucher & Customer Info -->
      <section class="info-section">
        <div class="info-col">
          <p><span class="info-label">ဝယ်သူအမည် -</span> <span class="editable-text" contenteditable="true"></span></p>
          <p><span class="info-label">ဖုန်းနံပါတ် -</span> <span class="editable-text" contenteditable="true"></span></p>
        </div>
        <div class="info-col info-right">
          <p><span class="info-label">ဘောင်ချာအမှတ် -</span> <span class="editable-text" contenteditable="true">ANT-0001</span></p>
          <p><span class="info-label">ရက်စွဲ -</span> <span class="editable-text" contenteditable="true">09-12-2026</span></p>
        </div>
      </section>

      <!-- ၃။ Itemized Table -->
      <section class="table-container">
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
              <td class="col-desc"><input type="text" class="tbl-input" placeholder="ပစ္စည်းအမည် ရိုက်ထည့်ပါ"></td>
              <td class="col-qty"><input type="number" class="tbl-input input-center qty-input" value="1" min="0" oninput="calculateTotal()"></td>
              <td class="col-price"><input type="number" class="tbl-input input-right price-input" value="0" min="0" oninput="calculateTotal()"></td>
              <td class="col-amount">
                <span class="row-amount">0</span>
                <button class="del-btn no-print" title="အတန်းဖျက်မည်" onclick="deleteRow(this)">X</button>
              </td>
            </tr>
          </tbody>
        </table>

        <!-- ကျသင့်ငွေ စုစုပေါင်း -->
        <div class="summary-wrapper">
          <table class="summary-table">
            <tr class="grand-total-row">
              <td class="summary-label">ကျသင့်ငွေ (Total)</td>
              <td class="summary-value" id="grandtotal-val">0 ကျပ်</td>
            </tr>
          </table>
        </div>
      </section>
    </div>

    <!-- ၄။ Footer Section -->
    <footer class="footer">
      <div class="note-box">
        <div class="blessing-bottom">ယုံကြည်စွာ အားပေးသည့်အတွက် အထူးကျေးဇူးတင်ရှိပါသည်။</div>
      </div>
    </footer>
  </div>

  <script>
    function formatEnglishNumber(num) {
      return Math.round(num).toLocaleString('en-US');
    }

    function updateRowNumbers() {
      const rows = document.querySelectorAll('#invoice-body tr');
      rows.forEach((row, index) => {
        row.querySelector('.row-num').textContent = String(index + 1);
      });
    }

    function addRow() {
      const tbody = document.getElementById('invoice-body');
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td class="col-no row-num"></td>
        <td class="col-desc"><input type="text" class="tbl-input" placeholder="ပစ္စည်းအမည် ရိုက်ထည့်ပါ"></td>
        <td class="col-qty"><input type="number" class="tbl-input input-center qty-input" value="1" min="0" oninput="calculateTotal()"></td>
        <td class="col-price"><input type="number" class="tbl-input input-right price-input" value="0" min="0" oninput="calculateTotal()"></td>
        <td class="col-amount">
          <span class="row-amount">0</span>
          <button class="del-btn no-print" title="အတန်းဖျက်မည်" onclick="deleteRow(this)">X</button>
        </td>
      `;
      tbody.appendChild(tr);
      updateRowNumbers();
      calculateTotal();
      tr.querySelector('.tbl-input').focus();
    }

    function deleteRow(btn) {
      const tbody = document.getElementById('invoice-body');
      if (tbody.rows.length > 1) {
        btn.closest('tr').remove();
        updateRowNumbers();
        calculateTotal();
      } else {
        alert("အနည်းဆုံး ပစ္စည်းစာရင်း (၁) ကြောင်း ရှိရပါမည်။");
      }
    }

    function calculateTotal() {
      const rows = document.querySelectorAll('#invoice-body tr');
      let total = 0;

      rows.forEach(row => {
        const qty = parseFloat(row.querySelector('.qty-input').value) || 0;
        const price = parseFloat(row.querySelector('.price-input').value) || 0;
        const amount = qty * price;
        total += amount;

        row.querySelector('.row-amount').textContent = formatEnglishNumber(amount);
      });

      document.getElementById('grandtotal-val').textContent = formatEnglishNumber(total) + ' ကျပ်';
    }

    window.onload = calculateTotal;
  </script>

</body>
</html>
