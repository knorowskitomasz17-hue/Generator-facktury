<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mój Generator Faktur v2</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="invoice-box">
        <h1>Faktura nr: <input type="text" id="invoice-number" placeholder="01/2026" class="invoice-number-input"></h1>
        
        <div class="info-section">
            <div>
                <h3>Sprzedawca (dane zostaną zapisane):</h3>
                <textarea id="vendor-info" placeholder="Nazwa firmy, NIP, Adres (zapisuje się automatycznie)"></textarea>
            </div>
            <div>
                <h3>Nabywca:</h3>
                <textarea placeholder="Dane klienta"></textarea>
            </div>
        </div>

        <table id="items-table">
            <thead>
                <tr>
                    <th>Produkt / Usługa</th>
                    <th style="width: 70px;">Ilość</th>
                    <th style="width: 110px;">Cena netto</th>
                    <th style="width: 110px;">Wartość Netto</th> <th style="width: 90px;">VAT %</th>
                    <th style="width: 100px;">Kwota VAT</th>   <th style="width: 120px;">Suma Brutto</th>
                    <th class="no-print" style="width: 50px;">Akcja</th>
                </tr>
            </thead>
            <tbody id="items-body">
                </tbody>
        </table>

        <button onclick="addRow()" class="no-print btn">Dodaj produkt</button>

        <div class="summary">
            <p><strong>Razem do zapłaty: <span id="total-amount">0.00</span> PLN</strong></p>
        </div>

        <button onclick="window.print()" class="no-print btn print-btn">Drukuj / Zapisz PDF</button>
    </div>

    <script src="script.js"></script>
</body>
</html>
// 1. FUNKCJA DODAJĄCA NOWY WIERSZ DO TABELI
function addRow() {
    const tableBody = document.getElementById('items-body');
    const row = document.createElement('tr');

    row.innerHTML = `
        <td><input type="text" placeholder="Nazwa usługi/produktu"></td>
        <td><input type="number" class="qty" value="1" min="0" step="any" oninput="calculate()"></td>
        <td><input type="number" class="price" value="0.00" min="0" step="0.01" oninput="calculate()"></td>
        <td class="row-net">0.00 PLN</td> <td>
            <select class="vat" onchange="calculate()">
                <option value="0.23">23%</option>
                <option value="0.08">8%</option>
                <option value="0.05">5%</option>
                <option value="0">0%</option>
            </select>
        </td>
        <td class="row-vat-amount">0.00 PLN</td> <td class="row-total">0.00 PLN</td>
        <td class="no-print"><button class="delete-btn" onclick="deleteRow(this)">❌</button></td>
    `;

    tableBody.appendChild(row);
    calculate();
}

// 2. FUNKCJA USUWANIA WIERSZA
function deleteRow(button) {
    const row = button.closest('tr');
    row.remove();
    calculate();
}

// 3. GŁÓWNA FUNKCJA OBLICZAJĄCA (Z NOWYMI KOLUMNAMI I BEZPIECZNYMI MATEMATYCZNIE GROSZAMI)
function calculate() {
    let grandTotalCents = 0; 
    const rows = document.querySelectorAll('#items-body tr');

    rows.forEach(row => {
        const qty = parseFloat(row.querySelector('.qty').value) || 0;
        const price = parseFloat(row.querySelector('.price').value) || 0;
        const vatRate = parseFloat(row.querySelector('.vat').value) || 0;

        // Obliczenia w groszach (unikamy problemów z zaokrągleniami zmiennoprzecinkowymi w JS)
        // Wartość netto pozycji = Ilość * Cena * 100 (zaokrąglona do pełnych groszy)
        const netCents = Math.round(qty * price * 100);
        
        // Kwota VAT = Wartość netto * Stawka VAT
        const vatAmountCents = Math.round(netCents * vatRate);
        
        // Suma brutto pozycji = Netto + VAT
        const totalCents = netCents + vatAmountCents;

        // Formatowanie i wyświetlanie wartości w wierszu (zamiana groszy z powrotem na PLN)
        row.querySelector('.row-net').innerText = (netCents / 100).toFixed(2) + " PLN";
        row.querySelector('.row-vat-amount').innerText = (vatAmountCents / 100).toFixed(2) + " PLN";
        row.querySelector('.row-total').innerText = (totalCents / 100).toFixed(2) + " PLN";
        
        // Dodawanie brutto wiersza do sumy całkowitej faktury
        grandTotalCents += totalCents;
    });

    // Wyświetlenie sumy końcowej na dole strony
    document.getElementById('total-amount').innerText = (grandTotalCents / 100).toFixed(2);
}

// 4. INICJALIZACJA APLIKACJI I OBSŁUGA LOCALSTORAGE
document.addEventListener('DOMContentLoaded', () => {
    // Pobranie elementów z DOM
    const vendorInput = document.getElementById('vendor-info');
    const invoiceNumInput = document.getElementById('invoice-number');

    // Wczytanie danych z localStorage (jeśli istnieją)
    if (localStorage.getItem('savedVendor')) {
        vendorInput.value = localStorage.getItem('savedVendor');
    }
    if (localStorage.getItem('savedInvoiceNumber')) {
        invoiceNumInput.value = localStorage.getItem('savedInvoiceNumber');
    }

    // Nasłuchiwanie zmian wprowadzanych przez użytkownika i automatyczny zapis
    vendorInput.addEventListener('input', () => {
        localStorage.setItem('savedVendor', vendorInput.value);
    });

    invoiceNumInput.addEventListener('input', () => {
        localStorage.setItem('savedInvoiceNumber', invoiceNumInput.value);
    });

    // Dodanie pierwszego wiersza na start
    addRow();
});
body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background-color: #f4f7f6;
    color: #333;
    padding: 40px 20px;
    margin: 0;
}

#invoice-box {
    max-width: 950px; /* Zwiększono szerokość, aby pomieścić nowe kolumny */
    margin: auto;
    padding: 40px;
    border: 1px solid #e1e1e1;
    background-color: #fff;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
    border-radius: 8px;
}

h1 {
    font-size: 24px;
    margin-bottom: 30px;
    border-bottom: 2px solid #333;
    padding-bottom: 10px;
}

.invoice-number-input {
    font-size: 24px;
    font-weight: bold;
    border: 1px dashed #ccc;
    padding: 2px 5px;
    width: 200px;
}

.info-section {
    display: flex;
    justify-content: space-between;
    margin-bottom: 30px;
    gap: 20px;
}

.info-section div {
    flex: 1;
}

h3 {
    margin-top: 0;
    font-size: 14px;
    color: #666;
    text-transform: uppercase;
}

textarea {
    width: 100%;
    height: 90px;
    border: 1px solid #ddd;
    border-radius: 4px;
    padding: 8px;
    resize: none;
    box-sizing: border-box;
    font-family: inherit;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-bottom: 20px;
}

th, td {
    border: 1px solid #e0e0e0;
    padding: 10px;
    text-align: left;
    font-size: 14px;
}

th {
    background-color: #f8f9fa;
    color: #555;
    font-weight: 600;
}

td input, td select {
    width: 100%;
    padding: 6px;
    border: 1px solid #ddd;
    border-radius: 4px;
    box-sizing: border-box;
}

/* Wyrównanie kolumn finansowych do prawej dla czytelności */
.row-net, .row-vat-amount, .row-total, #total-amount {
    text-align: right;
    font-weight: 500;
}

th:nth-child(4), th:nth-child(6), th:nth-child(7) {
    text-align: right;
}

.summary {
    text-align: right;
    font-size: 20px;
    margin-top: 20px;
    padding-top: 15px;
    border-top: 2px solid #eee;
}

.btn {
    background-color: #28a745;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: bold;
    transition: background 0.2s;
}

.btn:hover {
    background-color: #218838;
}

.print-btn {
    background-color: #007bff;
    float: right;
}

.print-btn:hover {
    background-color: #0069d9;
}

.delete-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 14px;
}

/* 🖨️ STYLIZACJA POD WYDRUK PDF */
@media print {
    .no-print {
        display: none !important;
    }
    body {
        background-color: #fff;
        padding: 0;
        color: #000;
    }
    #invoice-box {
        box-shadow: none;
        border: none;
        padding: 0;
        max-width: 100%;
    }
    input, textarea, select {
        border: none !important;
        background: transparent !important;
        padding: 0 !important;
        outline: none !important;
        appearance: none;
        -moz-appearance: none;
        -webkit-appearance: none;
    }
    textarea {
        height: auto !important;
    }
}
