
<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>အာရုဏ်သစ် - Voucher</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Myanmar:wght@400;500;600;700&display=swap" rel="stylesheet">

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
:root {
    --navy: #193650;
    --gold: #D6A94F;
    --cream: #FFF8E8;
    --ink: #222222;
    --line: #D9DEE2;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px 12px;
    background: #F3F4F5;
    color: var(--ink);
    font-family: "Noto Sans Myanmar", sans-serif;
}

/* MAIN CONTAINER */
.container {
    width: 100%;
    max-width: 850px;
    margin: auto;
    padding: 28px;
    background: #FFFFFF;
    border: 1px solid #E5E5E5;
    border-radius: 9px;
    box-shadow: 0 5px 18px rgba(0,0,0,.07);
}

/* TITLE */
h2 {
    margin: 0 0 25px;
    color: var(--navy);
    text-align: center;
    font-size: 24px;
}

/* FORM */
.form-row {
    display: flex;
    gap: 16px;
}

.form-group {
    flex: 1;
    min-width: 0;
    margin-bottom: 16px;
}

.item-name {
    flex: 2;
}

label {
    display: block;
    margin-bottom: 7px;
    color: var(--navy);
    font-size: 14px;
    font-weight: 700;
}

input {
    width: 100%;
    min-width: 0;
    height: 44px;
    padding: 9px 12px;
    border: 1px solid #D5DCE2;
    border-radius: 5px;
    background: #FFFFFF;
    color: var(--ink);
    font-family: inherit;
    font-size: 14px;
    outline: none;
}

input:focus {
    border-color: var(--gold);
    box-shadow: 0 0 0 3px rgba(214,169,79,.15);
}

hr {
    height: 1px;
    margin: 10px 0 22px;
    border: 0;
    background: var(--line);
}

/* BUTTONS */
button {
    width: 100%;
    padding: 13px 16px;
    border: none;
    border-radius: 5px;
    color: #FFFFFF;
    font-family: inherit;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
}

button:disabled {
    opacity: .6;
    cursor: wait;
}

.btn-add {
    margin: 0 0 22px;
    background: var(--navy);
}

.btn-pdf {
    margin-top: 20px;
    background: #A77B2D;
}

/* VOUCHER */
#printableVoucher {
    width: 100%;
    margin-top: 8px;
    padding: 24px;
    overflow: hidden;
    background: #FFFFFF;
}

/* HEADER */
.voucher-header {
    margin-bottom: 16px;
    padding-bottom: 14px;
    border-bottom: 4px solid var(--navy);
    text-align: center;
}

.blessing-top {
    margin-bottom: 8px;
    color: var(--gold);
    font-size: 17px;
    font-weight: 700;
}

.brand-row {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
}

.shop-logo {
    width: 72px;
    height: 72px;
    object-fit: contain;
}

.voucher-header h3 {
    margin: 0;
    color: var(--navy);
    font-size: 34px;
    font-weight: 700;
}

.shop-subtitle {
    margin-top: 7px;
    color: #263746;
    font-size: 16px;
    font-weight: 700;
}

.shop-address {
    margin-top: 5px;
    color: #222222;
    font-size: 13px;
}

.voucher-header p {
    margin: 5px 0 0;
    font-size: 13px;
}

/* CUSTOMER INFORMATION */
.voucher-info {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 15px;
    padding: 11px 13px;
    border: 1px solid #EAD9AD;
    border-radius: 7px;
    background: var(--cream);
    font-size: 13px;
    font-weight: 600;
}

.voucher-number {
    color: var(--navy);
    font-weight: 700;
}

/* TABLE */
.table-wrap {
    width: 100%;
}

table {
    width: 100%;
    border-collapse: collapse;
    table-layout: fixed;
}

th, td {
    padding: 9px 6px;
    border: 1px solid var(--line);
    overflow-wrap: anywhere;
}

th {
    background: var(--navy);
    color: #FFFFFF;
    text-align: center;
    font-size: 12px;
    font-weight: 700;
}

td {
    background: #FFFFFF;
    font-size: 12px;
}

tbody tr:nth-child(even) td {
    background: #FAFAFA;
}

.center {
    text-align: center;
}

.right {
    text-align: right;
}

.empty {
    padding: 20px;
    color: #888888;
    text-align: center;
}

/* TOTAL */
.total-section {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    width: 60%;
    min-width: 260px;
    margin: 15px 0 0 auto;
    padding: 11px 14px;
    border: 2px solid var(--navy);
    background: var(--cream);
    color: var(--navy);
    font-size: 15px;
    font-weight: 700;
}

/* FOOTER */
.voucher-footer {
    margin-top: 22px;
    padding-top: 11px;
    border-top: 1px solid #CCCCCC;
    color: var(--navy);
    text-align: center;
    font-size: 13px;
    font-weight: 700;
}

/* MOBILE RESPONSIVE */
@media screen and (max-width: 600px) {

    body {
        padding: 8px 5px;
    }

    .container {
        padding: 15px 10px;
        border-radius: 7px;
    }

    h2 {
        margin-bottom: 20px;
        font-size: 19px;
    }

    .form-row {
        flex-direction: column;
        gap: 0;
    }

    .form-group {
        width: 100%;
        margin-bottom: 13px;
    }

    label {
        font-size: 13px;
    }

    input {
        height: 43px;
        font-size: 13px;
    }

    button {
        font-size: 14px;
        padding: 12px;
    }

    #printableVoucher {
        padding: 12px 5px;
    }

    .voucher-header {
        padding-bottom: 11px;
    }

    .blessing-top {
        font-size: 13px;
    }

    .brand-row {
        gap: 7px;
    }

    .shop-logo {
        width: 48px;
        height: 48px;
    }

    .voucher-header h3 {
        font-size: 23px;
    }

    .shop-subtitle {
        font-size: 12px;
    }

    .shop-address,
    .voucher-header p {
        font-size: 9px;
    }

    .voucher-info {
        gap: 5px;
        padding: 8px 6px;
        font-size: 9px;
    }

    th, td {
        padding: 6px 2px;
        font-size: 9px;
    }

    .total-section {
        width: 75%;
        min-width: 0;
        padding: 8px 6px;
        font-size: 11px;
    }

    .voucher-footer {
        margin-top: 17px;
        font-size: 10px;
    }
}

/* VERY SMALL PHONES */
@media screen and (max-width: 360px) {

    .container {
        padding: 12px 7px;
    }

    .voucher-header h3 {
        font-size: 20px;
    }

    .shop-logo {
        width: 42px;
        height: 42px;
    }

    th, td {
        font-size: 8px;
        padding: 5px 1px;
    }

    .voucher-info {
        font-size: 8px;
    }

    .total-section {
        font-size: 10px;
    }
}

/* A5 PRINT */
@page {
    size: A5 portrait;
    margin: 7mm;
}

/* PRINT ONLY VOUCHER */
@media print {

    body {
        margin: 0;
        padding: 0;
        background: #FFFFFF;
    }

    .container {
        width: 100%;
        max-width: none;
        margin: 0;
        padding: 0;
        border: none;
        box-shadow: none;
    }

    h2,
    .form-row,
    .form-group,
    hr,
    .btn-add,
    .btn-pdf {
        display: none !important;
    }

    #printableVoucher {
        display: block !important;
        margin: 0;
        padding: 5px;
        box-shadow: none;
    }
}

/* PDF RENDERING SIZE */
.pdf-render {
    width: 560px !important;
    max-width: none !important;
    padding: 24px !important;
    background: #FFFFFF !important;
}

.pdf-render .voucher-header h3 {
    font-size: 34px !important;
}

.pdf-render .shop-logo {
    width: 72px !important;
    height: 72px !important;
}

.pdf-render .blessing-top {
    font-size: 17px !important;
}

.pdf-render .shop-subtitle {
    font-size: 16px !important;
}

.pdf-render .shop-address,
.pdf-render .voucher-header p {
    font-size: 13px !important;
}

.pdf-render .voucher-info {
    font-size: 13px !important;
}

.pdf-render th,
.pdf-render td {
    padding: 9px 6px !important;
    font-size: 12px !important;
}

.pdf-render .total-section {
    font-size: 15px !important;
}

.pdf-render .voucher-footer {
    font-size: 13px !important;
}
</style>
</head>

<body>

<div class="container">

    <h2>ဆိုင်ဘောင်ချာ ထုတ်ပေးသည့်စနစ်</h2>

    <!-- SHOP NAME AND PHONE -->
    <div class="form-row">

        <div class="form-group">
            <label>ဆိုင်အမည်</label>
            <input
                type="text"
                id="shopName"
                value="အာရုဏ်သစ်"
                oninput="updateHeader()">
        </div>

        <div class="form-group">
            <label>ဖုန်းနံပါတ်</label>
            <input
                type="text"
                id="shopPhone"
                value="09401649905 / 09401649949 / 09967825363"
                oninput="updateHeader()">
        </div>

    </div>

    <!-- CUSTOMER -->
    <div class="form-group">
        <label>ဝယ်ယူသူအမည်</label>
        <input
            type="text"
            id="custName"
            placeholder="ဝယ်ယူသူအမည်"
            oninput="updateHeader()">
    </div>

    <hr>

    <!-- ITEM INPUT -->
    <div class="form-row">

        <div class="form-group item-name">
            <label>အမျိုးအမည်</label>
            <input
                type="text"
                id="itemName"
                placeholder="ပစ္စည်းအမည်">
        </div>

        <div class="form-group">
            <label>ရေ</label>
            <input
                type="number"
                id="itemQty"
                placeholder="1"
                min="1"
                step="1">
        </div>

        <div class="form-group">
            <label>စျေးနှုန်း (ကျပ်)</label>
            <input
                type="number"
                id="itemPrice"
                placeholder="1000"
                min="0"
                step="any">
        </div>

    </div>

    <button type="button" class="btn-add" onclick="addItem()">
        + ပစ္စည်းထည့်မည်
    </button>

    <!-- VOUCHER -->
    <div id="printableVoucher">

        <div class="voucher-content">

            <!-- HEADER -->
            <div class="voucher-header">

                <div class="blessing-top">
                    မင်္ဂလာအပေါင်းနှင့် ပြည့်စုံပါစေ
                </div>

                <div class="brand-row">

                    <img
                        src="logooo.jpg"
                        alt="အာရုဏ်သစ် Logo"
                        class="shop-logo">

                    <h3 id="displayShopName">အာရုဏ်သစ်</h3>

                </div>

                <div class="shop-subtitle">
                    ဆိုင်ကယ်အပိုပစ္စည်းအရောင်းဆိုင်
                </div>

                <div class="shop-address">
                    62B 18*19 ကြား၊ အောင်မြေသာစံမြို့နယ်၊ မန္တလေးမြို့
                </div>

                <p id="displayShopPhone">
                    09401649905 / 09401649949 / 09967825363
                </p>

            </div>

            <!-- CUSTOMER INFORMATION -->
            <div class="voucher-info">

                <span id="displayCustName">
                    ဝယ်ယူသူ -
                </span>

                <span>
                    <br>
                    <span id="displayDate"></span>
                </span>

            </div>

            <!-- TABLE -->
            <div class="table-wrap">

                <table>

                    <colgroup>
                        <col style="width:8%">
                        <col style="width:40%">
                        <col style="width:12%">
                        <col style="width:20%">
                        <col style="width:20%">
                    </colgroup>

                    <thead>
                        <tr>
                            <th>စဉ်</th>
                            <th>ပစ္စည်းအမျိုးအမည်</th>
                            <th>ရေ</th>
                            <th>နှုန်း (ကျပ်)</th>
                            <th>သင့်ငွေ (ကျပ်)</th>
                        </tr>
                    </thead>

                    <tbody id="voucherBody">
                        <tr>
                            <td colspan="5" class="empty">
                                ပစ္စည်းထည့်ရန်
                            </td>
                        </tr>
                    </tbody>

                </table>

            </div>

            <!-- TOTAL -->
            <div class="total-section">
                <span>ကျသင့်ငွေ စုစုပေါင်း:</span>
                <span>
                    <span id="grandTotal">0</span> ကျပ်
                </span>
            </div>

        </div>

        <!-- FOOTER -->
        <div class="voucher-footer">
            ယုံကြည်စွာ အားပေးသည့်အတွက် အထူးကျေးဇူးတင်ရှိပါသည်။
        </div>

    </div>

    <!-- PDF DOWNLOAD -->
    <button
        type="button"
        class="btn-pdf"
        onclick="generatePDF()">
        PDF ဘောင်ချာ ဒေါင်းလုဒ်ဆွဲမည်
    </button>

</div>

<script>
"use strict";

let items = [];

/* FORMAT NUMBER */
function formatMoney(value) {
    return Number(value).toLocaleString("en-US", {
        maximumFractionDigits: 2
    });
}

/* UPDATE HEADER */
function updateHeader() {

    const shopName =
        document.getElementById("shopName").value.trim();

    const shopPhone =
        document.getElementById("shopPhone").value.trim();

    const customer =
        document.getElementById("custName").value.trim();

    document.getElementById("displayShopName").textContent =
        shopName || "အာရုဏ်သစ်";

    document.getElementById("displayShopPhone").textContent =
        shopPhone;

    document.getElementById("displayCustName").textContent =
        customer ? "ဝယ်ယူသူ - " + customer : "ဝယ်ယူသူ -";

    document.getElementById("displayDate").textContent =
        "ရက်စွဲ - " + new Date().toLocaleDateString("en-GB");
}

/* ADD ITEM */
function addItem() {

    const nameInput = document.getElementById("itemName");
    const qtyInput = document.getElementById("itemQty");
    const priceInput = document.getElementById("itemPrice");

    const name = nameInput.value.trim();
    const qty = Number(qtyInput.value);
    const price = Number(priceInput.value);

    if (!name) {
        alert("ပစ္စည်းအမည် ဖြည့်ပေးပါ။");
        nameInput.focus();
        return;
    }

    if (
        qtyInput.value === "" ||
        !Number.isInteger(qty) ||
        qty <= 0
    ) {
        alert("အရေအတွက်ကို 1 နှင့်အထက် ကိန်းပြည့်ဖြည့်ပေးပါ။");
        qtyInput.focus();
        return;
    }

    if (
        priceInput.value === "" ||
        !Number.isFinite(price) ||
        price <= 0
    ) {
        alert("စျေးနှုန်း မှန်ကန်စွာ ဖြည့်ပေးပါ။");
        priceInput.focus();
        return;
    }

    items.push({
        name: name,
        qty: qty,
        price: price,
        subtotal: qty * price
    });

    updateTable();

    nameInput.value = "";
    qtyInput.value = "";
    priceInput.value = "";

    nameInput.focus();
}

/* UPDATE TABLE */
function updateTable() {

    const tbody = document.getElementById("voucherBody");

    tbody.innerHTML = "";

    if (items.length === 0) {

        tbody.innerHTML = `
            <tr>
                <td colspan="5" class="empty">
                    ပစ္စည်းထည့်ရန်
                </td>
            </tr>
        `;

        document.getElementById("grandTotal").textContent = "0";
        return;
    }

    let total = 0;

    items.forEach((item, index) => {

        total += item.subtotal;

        const row = document.createElement("tr");

        const values = [
            index + 1,
            item.name,
            formatMoney(item.qty),
            formatMoney(item.price),
            formatMoney(item.subtotal)
        ];

        values.forEach((value, cellIndex) => {

            const cell = document.createElement("td");

            cell.textContent = value;

            if (cellIndex === 0 || cellIndex === 2) {
                cell.className = "center";
            }

            if (cellIndex === 3 || cellIndex === 4) {
                cell.className = "right";
            }

            row.appendChild(cell);
        });

        tbody.appendChild(row);
    });

    document.getElementById("grandTotal").textContent =
        formatMoney(total);
}

/* GENERATE A5 PDF */
async function generatePDF() {

    if (items.length === 0) {
        alert("PDF မထုတ်ခင် ပစ္စည်းအနည်းဆုံး ၁ ခု ထည့်ပေးပါ။");
        return;
    }

    if (
        typeof html2canvas === "undefined" ||
        !window.jspdf
    ) {
        alert("PDF Library မတက်ပါ။ Internet connection စစ်ပေးပါ။");
        return;
    }

    const button = document.querySelector(".btn-pdf");
    const voucher = document.getElementById("printableVoucher");

    let staging = null;

    try {

        button.disabled = true;
        button.textContent = "PDF ပြုလုပ်နေပါသည်...";

        if (document.fonts) {
            await document.fonts.ready;
        }

        /* WAIT FOR LOGO */
        const logo = voucher.querySelector(".shop-logo");

        if (logo && !logo.complete) {
            await new Promise(resolve => {
                logo.onload = resolve;
                logo.onerror = resolve;
            });
        }

        /* A5 PDF */
        const PDF = window.jspdf.jsPDF;
        const pdf = new PDF("p", "mm", "a5");

        const pageWidth = pdf.internal.pageSize.getWidth();
        const pageHeight = pdf.internal.pageSize.getHeight();

        const margin = 7;

        const availableWidth = pageWidth - margin * 2;
        const availableHeight = pageHeight - margin * 2;

        /* 8 ITEMS PER PAGE */
        const rowsPerPage = 8;

        const rows = Array.from(
            voucher.querySelectorAll("#voucherBody tr")
        );

        const pageCount = Math.ceil(rows.length / rowsPerPage);

        /* FIXED RENDER WIDTH FOR MOBILE AND DESKTOP */
        staging = document.createElement("div");

        staging.style.cssText =
            "position:fixed;left:-10000px;top:0;width:560px;background:#fff;";

        document.body.appendChild(staging);

        for (let pageIndex = 0; pageIndex < pageCount; pageIndex++) {

            const pageVoucher = voucher.cloneNode(true);

            pageVoucher.classList.add("pdf-render");

            pageVoucher.style.width = "560px";
            pageVoucher.style.margin = "0";

            const pageBody =
                pageVoucher.querySelector("#voucherBody");

            const start = pageIndex * rowsPerPage;
            const pageRows = rows.slice(start, start + rowsPerPage);

            pageBody.replaceChildren(
                ...pageRows.map(row => row.cloneNode(true))
            );

            /* TOTAL ON LAST PAGE ONLY */
            if (pageIndex !== pageCount - 1) {
                pageVoucher.querySelector(".total-section").style.display =
                    "none";
            }

            staging.replaceChildren(pageVoucher);

            /* WAIT FOR CLONED LOGO */
            const clonedLogo = pageVoucher.querySelector(".shop-logo");

            if (clonedLogo && !clonedLogo.complete) {
                await new Promise(resolve => {
                    clonedLogo.onload = resolve;
                    clonedLogo.onerror = resolve;
                });
            }

            const canvas = await html2canvas(pageVoucher, {
                scale: 2,
                useCORS: true,
                backgroundColor: "#ffffff",
                logging: false,
                windowWidth: 700
            });

            const image = canvas.toDataURL("image/png");

            let imageWidth = availableWidth;

            let imageHeight =
                canvas.height * imageWidth / canvas.width;

            /* FIT A5 PAGE */
            if (imageHeight > availableHeight) {

                imageHeight = availableHeight;

                imageWidth =
                    canvas.width * imageHeight / canvas.height;
            }

            const x = (pageWidth - imageWidth) / 2;

            if (pageIndex > 0) {
                pdf.addPage("a5", "portrait");
            }

            pdf.addImage(
                image,
                "PNG",
                x,
                margin,
                imageWidth,
                imageHeight
            );
        }

        /* FILE NAME */
        const shopName =
            document.getElementById("shopName").value.trim();

        const fileName = (shopName || "AyarunThit")
            .replace(/[\\/:*?"<>|]/g, "_")
            .replace(/\s+/g, "_");

        const date =
            new Date().toISOString().slice(0, 10);

        pdf.save(`${fileName}_Voucher_${date}.pdf`);

    } catch (error) {

        console.error(error);

        alert("PDF ထုတ်ရာတွင် Error ဖြစ်နေပါသည်။\n" + error.message);

    } finally {

        if (staging) {
            staging.remove();
        }

        button.disabled = false;
        button.textContent = "PDF ဘောင်ချာ ဒေါင်းလုဒ်ဆွဲမည်";
    }
}

/* ENTER KEY */
document.addEventListener("keydown", function(event) {

    const fields = ["itemName", "itemQty", "itemPrice"];

    if (
        event.key === "Enter" &&
        fields.includes(document.activeElement.id)
    ) {
        event.preventDefault();
        addItem();
    }
});

/* INITIALIZE */
updateHeader();
updateTable();

</script>

</body>
</html>
