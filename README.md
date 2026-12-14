
<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>အာရုဏ်သစ် - ဆိုင်ဘောင်ချာ</title>

    <!-- Myanmar Font -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Myanmar:wght@400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --navy: #193650;
            --gold: #D6A94F;
            --cream: #FFF8E8;
            --ink: #222222;
            --line: #D9DEE2;
            --white: #FFFFFF;
            --background: #F3F4F5;
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            padding: 30px 18px;
            background: var(--background);
            color: var(--ink);
            font-family: "Noto Sans Myanmar", sans-serif;
        }

        /* Main Container */
        .container {
            max-width: 850px;
            margin: auto;
            padding: 30px;
            background: var(--white);
            border: 1px solid #E5E5E5;
            border-radius: 8px;
            box-shadow: 0 5px 18px rgba(0, 0, 0, .07);
        }

        /* Page Title */
        h2 {
            margin: 0 0 25px;
            color: var(--navy);
            text-align: center;
            font-size: 24px;
            font-weight: 700;
        }

        /* Input Form */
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
            height: 44px;
            padding: 9px 12px;
            border: 1px solid #D5DCE2;
            border-radius: 5px;
            background: #FFFFFF;
            color: var(--ink);
            font-family: inherit;
            font-size: 14px;
            outline: none;
            transition: .2s;
        }

        input::placeholder {
            color: #A0AAB5;
        }

        input:focus {
            border-color: var(--gold);
            box-shadow: 0 0 0 3px rgba(214, 169, 79, .15);
        }

        /* Divider */
        hr {
            height: 1px;
            margin: 10px 0 22px;
            border: 0;
            background: var(--line);
        }

        /* Buttons */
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
            transition: .2s;
        }

        button:hover:not(:disabled) {
            filter: brightness(1.1);
            transform: translateY(-1px);
        }

        button:disabled {
            opacity: .65;
            cursor: not-allowed;
        }

        .btn-add {
            margin: 1px 0 22px;
            background: var(--navy);
        }

        .btn-pdf {
            margin-top: 20px;
            background: #A77B2D;
        }

        /* Voucher Paper */
        #printableVoucher {
            overflow: hidden;
            width: 100%;
            margin-top: 8px;
            padding: 28px;
            background: #FFFFFF;
            border: none;
            border-radius: 0;
            box-shadow: none;
        }

        .voucher-content {
            width: 100%;
        }

        /* Voucher Header */
        .voucher-header {
            margin-bottom: 18px;
            padding-bottom: 17px;
            border-bottom: 4px solid var(--navy);
            text-align: center;
        }

        .blessing-top {
            margin-bottom: 8px;
            color: var(--gold);
            font-size: 17px;
            font-weight: 700;
        }

        /* Logo and Shop Name */
        .brand-row {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
        }

        .shop-logo {
            width: 76px;
            height: 76px;
            object-fit: contain;
        }

        .voucher-header h3 {
            margin: 0;
            color: var(--navy);
            font-size: 34px;
            font-weight: 700;
        }

        /* Shop Information */
        .shop-subtitle {
            margin-top: 8px;
            color: #263746;
            font-size: 17px;
            font-weight: 700;
        }

        .shop-address {
            margin-top: 5px;
            color: #222222;
            font-size: 14px;
        }

        .voucher-header p {
            margin: 5px 0 0;
            color: #222222;
            font-size: 14px;
        }

        /* Customer Information */
        .voucher-info {
            display: flex;
            justify-content: space-between;
            gap: 12px;
            margin-bottom: 16px;
            padding: 12px 15px;
            border: 1px solid #EAD9AD;
            border-radius: 8px;
            background: var(--cream);
            color: var(--ink);
            font-size: 14px;
            font-weight: 600;
        }

        .voucher-number {
            color: var(--navy);
            font-weight: 700;
        }

        /* Product Table */
        table {
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed;
        }

        th,
        td {
            padding: 10px 8px;
            border: 1px solid var(--line);
        }

        th {
            background: var(--navy);
            color: #FFFFFF;
            text-align: center;
            font-size: 13px;
            font-weight: 700;
        }

        td {
            background: #FFFFFF;
            color: #222222;
            font-size: 13px;
            word-wrap: break-word;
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
            padding: 22px;
            color: #888888;
            text-align: center;
        }

        /* Grand Total */
        .total-section {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            margin-top: 16px;
            margin-left: auto;
            max-width: 430px;
            padding: 13px 16px;
            border: 2px solid var(--navy);
            background: var(--cream);
            color: var(--navy);
            text-align: right;
            font-size: 17px;
            font-weight: 700;
        }

        /* Voucher Footer */
        .voucher-footer {
            margin-top: 24px;
            padding-top: 12px;
            border-top: 1px solid #CCCCCC;
            color: var(--navy);
            text-align: center;
            font-size: 14px;
            font-weight: 700;
        }

        /* Print Settings */
        @page {
            size: A4 portrait;
            margin: 10mm;
        }

        @media print {
            body {
                padding: 0;
                background: #FFFFFF;
            }

            .container {
                max-width: none;
                margin: 0;
                padding: 0;
                border: none;
                border-radius: 0;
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
                margin: 0;
                padding: 10px;
                border: none;
                box-shadow: none;
            }
        }

        /* Mobile Responsive */
        @media (max-width: 600px) {
            body {
                padding: 12px 8px;
            }

            .container {
                padding: 16px 12px;
            }

            h2 {
                font-size: 21px;
            }

            .form-row {
                flex-direction: column;
                gap: 0;
            }

            #printableVoucher {
                padding: 15px 8px;
            }

            .voucher-header h3 {
                font-size: 25px;
            }

            .shop-logo {
                width: 55px;
                height: 55px;
            }

            .blessing-top {
                font-size: 14px;
            }

            .shop-subtitle {
                font-size: 14px;
            }

            .shop-address,
            .voucher-header p {
                font-size: 11px;
            }

            .voucher-info {
                padding: 9px;
                font-size: 11px;
            }

            th,
            td {
                padding: 7px 4px;
                font-size: 10px;
            }

            .total-section {
                font-size: 13px;
                padding: 10px;
            }

            .voucher-footer {
                font-size: 11px;
            }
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
                oninput="updateHeader()"
            >
        </div>

        <div class="form-group">
            <label>ဖုန်းနံပါတ်</label>
            <input
                type="text"
                id="shopPhone"
                value="09401649905 / 09401649949 / 09967825363"
                oninput="updateHeader()"
            >
        </div>

    </div>

    <!-- CUSTOMER NAME -->
    <div class="form-group">
        <label>ဝယ်ယူသူအမည်</label>
        <input
            type="text"
            id="custName"
            placeholder="ဝယ်ယူသူအမည်"
            oninput="updateHeader()"
        >
    </div>

    <hr>

    <!-- ITEM INPUT -->
    <div class="form-row">

        <div class="form-group item-name">
            <label>အမျိုးအမည်</label>
            <input
                type="text"
                id="itemName"
                placeholder="ပစ္စည်းအမည်"
            >
        </div>

        <div class="form-group">
            <label>ခုရေ</label>
            <input
                type="number"
                id="itemQty"
                placeholder="1"
                min="1"
            >
        </div>

        <div class="form-group">
            <label>စျေးနှုန်း (ကျပ်)</label>
            <input
                type="number"
                id="itemPrice"
                placeholder="1000"
                min="0"
            >
        </div>

    </div>

    <button
        type="button"
        class="btn-add"
        onclick="addItem()"
    >
        + ပစ္စည်းထည့်မည်
    </button>

    <!-- ===== VOUCHER ===== -->
    <div id="printableVoucher">

        <div class="voucher-content">

            <!-- VOUCHER HEADER -->
            <div class="voucher-header">

                <div class="blessing-top">
                    မင်္ဂလာအပေါင်းနှင့် ပြည့်စုံပါစေ
                </div>

                <div class="brand-row">

                    <img
                        src="logooo.jpg"
                        alt="အာရုဏ်သစ် Logo"
                        class="shop-logo"
                    >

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

            <!-- CUSTOMER AND DATE -->
            <div class="voucher-info">

                <span id="displayCustName">
                    ဝယ်ယူသူ -
                </span>

                <span>
                    <span class="voucher-number">ဘောင်ချာအမှတ် -</span>
                    ANT-0001
                    <br>
                    <span id="displayDate"></span>
                </span>

            </div>

            <!-- ITEM TABLE -->
            <table>

                <thead>
                    <tr>
                        <th width="8%">စဉ်</th>
                        <th>ပစ္စည်းအမျိုးအမည်</th>
                        <th width="12%">ရေ</th>
                        <th width="25%">နှုန်း (ကျပ်)</th>
                        <th width="25%">သင့်ငွေ (ကျပ်)</th>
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

    <!-- PDF BUTTON -->
    <button
        type="button"
        class="btn-pdf"
        onclick="generatePDF()"
    >
        PDF ဘောင်ချာ ဒေါင်းလုဒ်ဆွဲမည်
    </button>

</div>

<!-- PDF LIBRARIES -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<script>
"use strict";

let items = [];

/* FORMAT MONEY */
function formatMoney(value) {
    return Number(value).toLocaleString("en-US", {
        maximumFractionDigits: 2
    });
}

/* UPDATE SHOP HEADER */
function updateHeader() {

    const shopName =
        document.getElementById("shopName").value.trim();

    const shopPhone =
        document.getElementById("shopPhone").value.trim();

    const custName =
        document.getElementById("custName").value.trim();

    document.getElementById("displayShopName").textContent =
        shopName || "အာရုဏ်သစ်";

    document.getElementById("displayShopPhone").textContent =
        shopPhone;

    document.getElementById("displayCustName").textContent =
        custName ? "ဝယ်ယူသူ - " + custName : "ဝယ်ယူသူ -";

    const date = new Date().toLocaleDateString("en-GB");

    document.getElementById("displayDate").textContent =
        "ရက်စွဲ - " + date;
}

/* ADD ITEM */
function addItem() {

    const nameInput =
        document.getElementById("itemName");

    const qtyInput =
        document.getElementById("itemQty");

    const priceInput =
        document.getElementById("itemPrice");

    const name = nameInput.value.trim();

    const qty = Number(qtyInput.value);

    const price = Number(priceInput.value);

    if (name === "") {
        alert("ပစ္စည်းအမည် ဖြည့်ပေးပါ။");
        nameInput.focus();
        return;
    }

    if (!Number.isFinite(qty) || qty <= 0) {
        alert("အရေအတွက် မှန်ကန်စွာ ဖြည့်ပေးပါ။");
        qtyInput.focus();
        return;
    }

    if (!Number.isFinite(price) || price <= 0) {
        alert("စျေးနှုန်း မှန်ကန်စွာ ဖြည့်ပေးပါ။");
        priceInput.focus();
        return;
    }

    const subtotal = qty * price;

    items.push({
        name,
        qty,
        price,
        subtotal
    });

    updateTable();

    nameInput.value = "";
    qtyInput.value = "";
    priceInput.value = "";

    nameInput.focus();
}

/* UPDATE TABLE */
function updateTable() {

    const tbody =
        document.getElementById("voucherBody");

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

    items.forEach(function(item, index) {

        total += item.subtotal;

        const row = document.createElement("tr");

        const numberCell = document.createElement("td");
        numberCell.textContent = index + 1;
        numberCell.className = "center";

        const nameCell = document.createElement("td");
        nameCell.textContent = item.name;

        const qtyCell = document.createElement("td");
        qtyCell.textContent = formatMoney(item.qty);
        qtyCell.className = "center";

        const priceCell = document.createElement("td");
        priceCell.textContent = formatMoney(item.price);
        priceCell.className = "right";

        const subtotalCell = document.createElement("td");
        subtotalCell.textContent = formatMoney(item.subtotal);
        subtotalCell.className = "right";

        row.append(
            numberCell,
            nameCell,
            qtyCell,
            priceCell,
            subtotalCell
        );

        tbody.appendChild(row);

    });

    document.getElementById("grandTotal").textContent =
        formatMoney(total);
}

/* GENERATE PDF */
async function generatePDF() {

    if (items.length === 0) {
        alert("PDF မထုတ်ခင် ပစ္စည်းအနည်းဆုံး ၁ ခု ထည့်ပေးပါ။");
        return;
    }

    if (typeof html2canvas === "undefined") {
        alert("html2canvas မတက်ပါ။ Internet connection စစ်ပေးပါ။");
        return;
    }

    if (!window.jspdf || !window.jspdf.jsPDF) {
        alert("jsPDF မတက်ပါ။ Internet connection စစ်ပေးပါ။");
        return;
    }

    const voucher =
        document.getElementById("printableVoucher");

    const button =
        document.querySelector(".btn-pdf");

    const rowsPerPage = 12;

    const rows =
        Array.from(document.querySelectorAll("#voucherBody tr"));

    const pageCount =
        Math.ceil(rows.length / rowsPerPage);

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

        const PDF = window.jspdf.jsPDF;

        const pdf = new PDF("p", "mm", "a4");

        const pageWidth =
            pdf.internal.pageSize.getWidth();

        const pageHeight =
            pdf.internal.pageSize.getHeight();

        const margin = 10;

        const printableWidth =
            pageWidth - margin * 2;

        const printableHeight =
            pageHeight - margin * 2;

        const voucherWidth =
            Math.ceil(voucher.getBoundingClientRect().width);

        /* TEMPORARY PDF AREA */
        staging = document.createElement("div");

        staging.style.cssText =
            `position:fixed;left:0;top:0;width:${voucherWidth}px;z-index:2147483647;background:#fff;`;

        document.body.appendChild(staging);

        /* CREATE PDF PAGES */
        for (
            let pageIndex = 0;
            pageIndex < pageCount;
            pageIndex++
        ) {

            const pageVoucher = voucher.cloneNode(true);

            pageVoucher.style.width = `${voucherWidth}px`;
            pageVoucher.style.maxWidth = "none";
            pageVoucher.style.margin = "0";

            const pageBody =
                pageVoucher.querySelector("#voucherBody");

            const pageRows = rows.slice(
                pageIndex * rowsPerPage,
                (pageIndex + 1) * rowsPerPage
            );

            pageBody.replaceChildren(
                ...pageRows.map(row => row.cloneNode(true))
            );

            /* TOTAL ONLY ON LAST PAGE */
            if (pageIndex < pageCount - 1) {
                pageVoucher.querySelector(".total-section").style.display =
                    "none";
            }

            staging.replaceChildren(pageVoucher);

            /* CONVERT VOUCHER TO IMAGE */
            const canvas = await html2canvas(pageVoucher, {
                scale: 2,
                useCORS: true,
                backgroundColor: "#ffffff",
                logging: false
            });

            const image = canvas.toDataURL("image/png");

            let imageWidth = printableWidth;

            let imageHeight =
                canvas.height * imageWidth / canvas.width;

            if (imageHeight > printableHeight) {

                imageHeight = printableHeight;

                imageWidth =
                    canvas.width * imageHeight / canvas.height;
            }

            const x =
                margin + (printableWidth - imageWidth) / 2;

            if (pageIndex > 0) {
                pdf.addPage();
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

        /* PDF FILE NAME */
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

        alert(
            "PDF ထုတ်ရာတွင် Error ဖြစ်နေပါသည်။\n\n" +
            error.message
        );

    } finally {

        if (staging) {
            staging.remove();
        }

        button.disabled = false;
        button.textContent = "PDF ဘောင်ချာ ဒေါင်းလုဒ်ဆွဲမည်";
    }
}

/* ENTER KEY TO ADD ITEM */
document.addEventListener("keydown", function(event) {

    const itemFields = [
        "itemName",
        "itemQty",
        "itemPrice"
    ];

    if (
        event.key === "Enter" &&
        itemFields.includes(document.activeElement.id)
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
