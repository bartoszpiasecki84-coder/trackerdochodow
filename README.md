<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tracker Dochodów - Gabinet</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }
        
        .main-content {
            padding: 30px;
        }
        
        .quick-add-section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 30px;
        }
        
        .amount-btn {
            padding: 10px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            border: 2px solid;
            transition: all 0.3s;
        }
        
        .amount-btn:hover {
            transform: scale(1.05);
        }
        
        .cash-btn {
            background: #d4edda;
            color: #155724;
            border-color: #28a745;
        }
        
        .transfer-btn {
            background: #d1ecf1;
            color: #0c5460;
            border-color: #17a2b8;
        }
        
        .category-section {
            background: white;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 15px;
        }
        
        .category-title {
            font-weight: bold;
            color: #667eea;
            margin-bottom: 10px;
            text-align: center;
            font-size: 1.2em;
        }
        
        .buttons-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
            gap: 10px;
        }
        
        .training-btn {
            background: #ffc107;
            color: #333;
            padding: 15px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
        }
        
        .other-buttons {
            display: flex;
            gap: 10px;
        }
        
        .other-btn {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            font-weight: 600;
            color: white;
        }
        
        .custom-form {
            background: white;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            padding: 20px;
            margin-top: 20px;
        }
        
        .form-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 15px;
        }
        
        .form-group {
            display: flex;
            flex-direction: column;
        }
        
        .form-group label {
            color: #666;
            margin-bottom: 5px;
            font-weight: 500;
        }
        
        .form-group input, .form-group select {
            padding: 10px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 16px;
        }
        
        .add-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
        }
        
        .stats-section {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .stat-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
        }
        
        .stat-value {
            font-size: 2em;
            font-weight: bold;
            margin: 10px 0;
        }
        
        .transactions-section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
        }
        
        .transactions-list {
            background: white;
            border-radius: 10px;
            max-height: 400px;
            overflow-y: auto;
            margin-top: 20px;
        }
        
        .transaction-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            border-bottom: 1px solid #e0e0e0;
        }
        
        .transaction-item:hover {
            background: #f5f5f5;
        }
        
        .delete-btn {
            background: #dc3545;
            color: white;
            border: none;
            padding: 5px 10px;
            border-radius: 5px;
            cursor: pointer;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 15px;
            max-width: 500px;
            width: 90%;
        }
        
        .close {
            float: right;
            font-size: 30px;
            cursor: pointer;
        }
        
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: #28a745;
            color: white;
            padding: 15px 25px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            z-index: 2000;
            display: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>💰 Tracker Dochodów</h1>
            <p>Gabinet Psychologiczny</p>
        </div>
        
        <div class="main-content">
            <!-- Szybkie dodawanie -->
            <div class="quick-add-section">
                <h2>⚡ Szybkie dodawanie</h2>
                
                <!-- Pacjenci -->
                <div class="category-section">
                    <div class="category-title">👥 PACJENCI</div>
                    <div class="buttons-grid">
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 150)">💵 150 zł</button>
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 160)">💵 160 zł</button>
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 200)">💵 200 zł</button>
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 250)">💵 250 zł</button>
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 290)">💵 290 zł</button>
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 300)">💵 300 zł</button>
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 350)">💵 350 zł</button>
                        <button class="amount-btn cash-btn" onclick="quickAdd('Pacjenci', 'Gotówka', 500)">💵 500 zł</button>
                        
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 150)">💳 150 zł</button>
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 160)">💳 160 zł</button>
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 200)">💳 200 zł</button>
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 250)">💳 250 zł</button>
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 290)">💳 290 zł</button>
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 300)">💳 300 zł</button>
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 350)">💳 350 zł</button>
                        <button class="amount-btn transfer-btn" onclick="quickAdd('Pacjenci', 'Przelew', 500)">💳 500 zł</button>
                    </div>
                </div>
                
                <!-- Szkolenia -->
                <div class="category-section">
                    <div class="category-title">🎓 SZKOLENIA</div>
                    <button class="training-btn" onclick="openTrainingModal()">➕ Dodaj szkolenie</button>
                </div>
                
                <!-- Inne -->
                <div class="category-section">
                    <div class="category-title">📋 INNE</div>
                    <div class="other-buttons">
                        <button class="other-btn" style="background: #28a745;" onclick="openOtherModal('Gotówka')">💵 Gotówka</button>
                        <button class="other-btn" style="background: #17a2b8;" onclick="openOtherModal('Przelew')">💳 Przelew</button>
                    </div>
                </div>
                
                <!-- Formularz niestandardowy -->
                <div class="custom-form">
                    <h3>➕ Dodaj niestandardowy wpis</h3>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Kwota (zł)</label>
                            <input type="number" id="customAmount" placeholder="np. 300">
                        </div>
                        <div class="form-group">
                            <label>Kategoria</label>
                            <select id="customCategory">
                                <option value="Pacjenci">Pacjenci</option>
                                <option value="Szkolenia">Szkolenia</option>
                                <option value="Inne">Inne</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Forma płatności</label>
                            <select id="customPayment">
                                <option value="Gotówka">Gotówka</option>
                                <option value="Przelew">Przelew</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Data</label>
                            <input type="date" id="customDate">
                        </div>
                    </div>
                    <button class="add-btn" onclick="addCustom()">Dodaj wpis</button>
                </div>
            </div>
            
            <!-- Statystyki -->
            <div class="stats-section">
                <div class="stat-card">
                    <h3>DZIŚ</h3>
                    <div class="stat-value" id="todayTotal">0 zł</div>
                    <div id="todayDetails">Gotówka: 0 zł | Przelew: 0 zł</div>
                </div>
                <div class="stat-card">
                    <h3>TEN TYDZIEŃ</h3>
                    <div class="stat-value" id="weekTotal">0 zł</div>
                    <div id="weekDetails">Gotówka: 0 zł | Przelew: 0 zł</div>
                </div>
                <div class="stat-card">
                    <h3>TEN MIESIĄC</h3>
                    <div class="stat-value" id="monthTotal">0 zł</div>
                    <div id="monthDetails">Gotówka: 0 zł | Przelew: 0 zł</div>
                </div>
                <div class="stat-card">
                    <h3>TEN ROK</h3>
                    <div class="stat-value" id="yearTotal">0 zł</div>
                    <div id="yearDetails">Gotówka: 0 zł | Przelew: 0 zł</div>
                </div>
            </div>
            
            <!-- Historia -->
            <div class="transactions-section">
                <h2>📊 Historia transakcji</h2>
                <div class="transactions-list" id="transactionsList"></div>
            </div>
            
            <!-- Sekcja Backup -->
            <div class="transactions-section" style="margin-top: 30px; background: #fff3cd; border: 2px solid #ffc107;">
                <h2>💾 Zarządzanie danymi</h2>
                <p style="margin: 15px 0; color: #856404;">
                    <strong>Uwaga:</strong> Dane są przechowywane lokalnie w przeglądarce. 
                    Czyszczenie historii przeglądarki usunie wszystkie wpisy! 
                    Regularnie eksportuj dane dla bezpieczeństwa.
                </p>
                <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                    <button class="add-btn" style="background: #28a745;" onclick="exportData()">
                        📥 Eksportuj dane (zapisz plik)
                    </button>
                    <button class="add-btn" style="background: #17a2b8;" onclick="document.getElementById('importFile').click()">
                        📤 Importuj dane (wczytaj plik)
                    </button>
                    <input type="file" id="importFile" accept=".json" style="display: none;" onchange="importData(event)">
                    <button class="add-btn" style="background: #ffc107; color: #333;" onclick="exportToCSV()">
                        📊 Eksport do Excel (CSV)
                    </button>
                    <button class="add-btn" style="background: #6c757d;" onclick="generatePDF()">
                        📄 Generuj raport PDF
                    </button>
                    <button class="add-btn" style="background: #dc3545;" onclick="clearAllData()">
                        🗑️ Wyczyść wszystkie dane
                    </button>
                </div>
                <div style="margin-top: 15px; padding: 15px; background: #d4edda; border-radius: 8px;">
                    <strong>💡 Wskazówka:</strong> Eksportuj dane co tydzień do pliku. 
                    Możesz też skopiować poniższy kod i zapisać w notatniku:
                    <div style="margin-top: 10px;">
                        <button onclick="showBackupCode()" style="padding: 8px 15px; background: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer;">
                            Pokaż kod backup
                        </button>
                    </div>
                    <textarea id="backupCode" style="width: 100%; height: 100px; margin-top: 10px; display: none; font-family: monospace; font-size: 12px;"></textarea>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Modal -->
    <div class="modal" id="modal">
        <div class="modal-content">
            <span class="close" onclick="closeModal()">&times;</span>
            <h3 id="modalTitle">Dodaj wpis</h3>
            <div class="form-group" style="margin-top: 20px;">
                <label>Kwota (zł)</label>
                <input type="number" id="modalAmount" placeholder="np. 150">
            </div>
            <div class="form-group" id="paymentGroup" style="margin-top: 15px;">
                <label>Forma płatności</label>
                <select id="modalPayment">
                    <option value="Gotówka">Gotówka</option>
                    <option value="Przelew">Przelew</option>
                </select>
            </div>
            <div class="form-group" style="margin-top: 15px;">
                <label>Opis (opcjonalnie)</label>
                <input type="text" id="modalDescription" placeholder="np. Warsztaty">
            </div>
            <button class="add-btn" onclick="addFromModal()" style="margin-top: 20px; width: 100%;">Dodaj</button>
        </div>
    </div>
    
    <!-- Notification -->
    <div class="notification" id="notification"></div>

<script>
// Dane
let transactions = [];
let modalMode = '';
let modalPaymentType = '';

// Inicjalizacja
document.addEventListener('DOMContentLoaded', function() {
    document.getElementById('customDate').valueAsDate = new Date();
    loadTransactions();
    updateStats();
    displayTransactions();
});

// Szybkie dodawanie
function quickAdd(category, payment, amount) {
    const transaction = {
        id: Date.now(),
        amount: amount,
        category: category,
        payment: payment,
        date: new Date().toISOString(),
        description: `${category} - szybkie dodanie`
    };
    
    transactions.unshift(transaction);
    saveTransactions();
    updateStats();
    displayTransactions();
    showNotification(`Dodano: ${amount} zł (${category} - ${payment})`);
}

// Modal dla szkoleń
function openTrainingModal() {
    modalMode = 'training';
    document.getElementById('modalTitle').textContent = 'Dodaj szkolenie';
    document.getElementById('paymentGroup').style.display = 'block';
    document.getElementById('modal').style.display = 'flex';
    document.getElementById('modalAmount').focus();
}

// Modal dla innych
function openOtherModal(payment) {
    modalMode = 'other';
    modalPaymentType = payment;
    document.getElementById('modalTitle').textContent = `Inne - ${payment}`;
    document.getElementById('paymentGroup').style.display = 'none';
    document.getElementById('modal').style.display = 'flex';
    document.getElementById('modalAmount').focus();
}

// Zamknij modal
function closeModal() {
    document.getElementById('modal').style.display = 'none';
    document.getElementById('modalAmount').value = '';
    document.getElementById('modalDescription').value = '';
}

// Dodaj z modala
function addFromModal() {
    const amount = parseFloat(document.getElementById('modalAmount').value);
    
    if (!amount || amount <= 0) {
        alert('Wprowadź poprawną kwotę!');
        return;
    }
    
    let category, payment, description;
    
    if (modalMode === 'training') {
        category = 'Szkolenia';
        payment = document.getElementById('modalPayment').value;
        description = document.getElementById('modalDescription').value || 'Szkolenie';
    } else {
        category = 'Inne';
        payment = modalPaymentType;
        description = document.getElementById('modalDescription').value || 'Inne - wpis';
    }
    
    const transaction = {
        id: Date.now(),
        amount: amount,
        category: category,
        payment: payment,
        date: new Date().toISOString(),
        description: description
    };
    
    transactions.unshift(transaction);
    saveTransactions();
    updateStats();
    displayTransactions();
    closeModal();
    showNotification(`Dodano: ${amount} zł (${category} - ${payment})`);
}

// Dodaj niestandardowy
function addCustom() {
    const amount = parseFloat(document.getElementById('customAmount').value);
    const category = document.getElementById('customCategory').value;
    const payment = document.getElementById('customPayment').value;
    const date = document.getElementById('customDate').value;
    
    if (!amount || amount <= 0) {
        alert('Wprowadź poprawną kwotę!');
        return;
    }
    
    const transaction = {
        id: Date.now(),
        amount: amount,
        category: category,
        payment: payment,
        date: new Date(date + 'T12:00:00').toISOString(),
        description: `${category} - wpis`
    };
    
    transactions.unshift(transaction);
    saveTransactions();
    updateStats();
    displayTransactions();
    
    document.getElementById('customAmount').value = '';
    showNotification(`Dodano: ${amount} zł (${category} - ${payment})`);
}

// Zapisz transakcje
function saveTransactions() {
    localStorage.setItem('incomeTransactions', JSON.stringify(transactions));
}

// Załaduj transakcje
function loadTransactions() {
    const saved = localStorage.getItem('incomeTransactions');
    if (saved) {
        transactions = JSON.parse(saved);
    }
}

// Usuń transakcję
function deleteTransaction(id) {
    if (confirm('Czy na pewno usunąć?')) {
        transactions = transactions.filter(t => t.id !== id);
        saveTransactions();
        updateStats();
        displayTransactions();
    }
}

// Wyświetl transakcje
function displayTransactions() {
    const list = document.getElementById('transactionsList');
    
    if (transactions.length === 0) {
        list.innerHTML = '<div style="padding: 20px; text-align: center;">Brak transakcji</div>';
        return;
    }
    
    list.innerHTML = transactions.slice(0, 50).map(t => {
        const date = new Date(t.date).toLocaleDateString('pl-PL');
        return `
            <div class="transaction-item">
                <div>
                    <strong>${t.category}</strong> - ${t.payment}<br>
                    <small>${t.description}</small>
                </div>
                <div>
                    <strong>${t.amount} zł</strong><br>
                    <small>${date}</small>
                </div>
                <button class="delete-btn" onclick="deleteTransaction(${t.id})">X</button>
            </div>
        `;
    }).join('');
}

// Aktualizuj statystyki
function updateStats() {
    const now = new Date();
    const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
    const weekStart = new Date(today);
    weekStart.setDate(weekStart.getDate() - weekStart.getDay() + 1);
    const monthStart = new Date(now.getFullYear(), now.getMonth(), 1);
    const yearStart = new Date(now.getFullYear(), 0, 1);
    
    updatePeriodStats(today, 'today');
    updatePeriodStats(weekStart, 'week');
    updatePeriodStats(monthStart, 'month');
    updatePeriodStats(yearStart, 'year');
}

// Aktualizuj statystyki okresu
function updatePeriodStats(startDate, period) {
    const filtered = transactions.filter(t => new Date(t.date) >= startDate);
    const total = filtered.reduce((sum, t) => sum + t.amount, 0);
    const cash = filtered.filter(t => t.payment === 'Gotówka').reduce((sum, t) => sum + t.amount, 0);
    const transfer = filtered.filter(t => t.payment === 'Przelew').reduce((sum, t) => sum + t.amount, 0);
    
    document.getElementById(period + 'Total').textContent = total + ' zł';
    document.getElementById(period + 'Details').textContent = `Gotówka: ${cash} zł | Przelew: ${transfer} zł`;
}

// Powiadomienie
function showNotification(message) {
    const notification = document.getElementById('notification');
    notification.textContent = message;
    notification.style.display = 'block';
    
    setTimeout(() => {
        notification.style.display = 'none';
    }, 3000);
}

// FUNKCJE BACKUP I EKSPORT

// Eksportuj dane do pliku JSON
function exportData() {
    const dataToExport = {
        version: '1.0',
        exportDate: new Date().toISOString(),
        transactions: transactions,
        metadata: {
            totalTransactions: transactions.length,
            totalAmount: transactions.reduce((sum, t) => sum + t.amount, 0),
            dateRange: {
                from: transactions.length > 0 ? transactions[transactions.length - 1].date : null,
                to: transactions.length > 0 ? transactions[0].date : null
            }
        }
    };
    
    const jsonString = JSON.stringify(dataToExport, null, 2);
    const blob = new Blob([jsonString], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    
    const link = document.createElement('a');
    link.href = url;
    link.download = `tracker_backup_${new Date().toISOString().split('T')[0]}.json`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    
    showNotification('Dane wyeksportowane! Zapisz plik w bezpiecznym miejscu.');
}

// Importuj dane z pliku
function importData(event) {
    const file = event.target.files[0];
    if (!file) return;
    
    const reader = new FileReader();
    reader.onload = function(e) {
        try {
            const imported = JSON.parse(e.target.result);
            
            if (!imported.transactions || !Array.isArray(imported.transactions)) {
                alert('Nieprawidłowy format pliku!');
                return;
            }
            
            const confirmMsg = `Znaleziono ${imported.transactions.length} transakcji.\n` +
                              `Suma: ${imported.metadata?.totalAmount || 'nieznana'} zł\n\n` +
                              `Czy chcesz:\n` +
                              `OK - Zastąpić obecne dane\n` +
                              `Anuluj - Dodać do obecnych danych`;
            
            if (confirm(confirmMsg)) {
                // Zastąp dane
                transactions = imported.transactions;
            } else {
                // Dodaj do obecnych
                transactions = [...imported.transactions, ...transactions];
            }
            
            // Sortuj po dacie
            transactions.sort((a, b) => new Date(b.date) - new Date(a.date));
            
            saveTransactions();
            updateStats();
            displayTransactions();
            showNotification(`Zaimportowano ${imported.transactions.length} transakcji!`);
        } catch (error) {
            alert('Błąd podczas importowania pliku: ' + error.message);
        }
    };
    reader.readAsText(file);
    
    // Wyczyść input żeby można było importować ten sam plik ponownie
    event.target.value = '';
}

// Eksport do CSV
function exportToCSV() {
    let csv = '\ufeff'; // BOM dla polskich znaków
    csv += 'Data,Kategoria,Forma płatności,Kwota,Opis\n';
    
    transactions.forEach(t => {
        const date = new Date(t.date).toLocaleDateString('pl-PL');
        csv += `"${date}","${t.category}","${t.payment}",${t.amount},"${t.description}"\n`;
    });
    
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `dochody_${new Date().toISOString().split('T')[0]}.csv`;
    link.click();
    
    showNotification('Wyeksportowano do CSV - otwórz w Excel!');
}

// Generuj PDF
function generatePDF() {
    const now = new Date();
    const monthStart = new Date(now.getFullYear(), now.getMonth(), 1);
    const monthTransactions = transactions.filter(t => new Date(t.date) >= monthStart);
    
    const stats = {
        pacjenci: monthTransactions.filter(t => t.category === 'Pacjenci').reduce((sum, t) => sum + t.amount, 0),
        szkolenia: monthTransactions.filter(t => t.category === 'Szkolenia').reduce((sum, t) => sum + t.amount, 0),
        inne: monthTransactions.filter(t => t.category === 'Inne').reduce((sum, t) => sum + t.amount, 0),
        gotowka: monthTransactions.filter(t => t.payment === 'Gotówka').reduce((sum, t) => sum + t.amount, 0),
        przelew: monthTransactions.filter(t => t.payment === 'Przelew').reduce((sum, t) => sum + t.amount, 0)
    };
    
    const total = stats.gotowka + stats.przelew;
    
    const html = `
        <html>
        <head>
            <meta charset="UTF-8">
            <style>
                body { font-family: Arial; padding: 40px; }
                h1 { color: #667eea; }
                table { width: 100%; border-collapse: collapse; }
                th, td { padding: 10px; border: 1px solid #ddd; }
                th { background: #667eea; color: white; }
                .summary { background: #f0f7ff; padding: 20px; border-radius: 10px; margin: 20px 0; }
            </style>
        </head>
        <body>
            <h1>Raport miesięczny - ${now.toLocaleDateString('pl-PL', { month: 'long', year: 'numeric' })}</h1>
            
            <div class="summary">
                <h2>Podsumowanie</h2>
                <p><strong>SUMA:</strong> ${total} zł</p>
                <p><strong>Gotówka:</strong> ${stats.gotowka} zł | <strong>Przelewy:</strong> ${stats.przelew} zł</p>
                <hr>
                <p><strong>Pacjenci:</strong> ${stats.pacjenci} zł</p>
                <p><strong>Szkolenia:</strong> ${stats.szkolenia} zł</p>
                <p><strong>Inne:</strong> ${stats.inne} zł</p>
            </div>
            
            <h2>Szczegółowe transakcje</h2>
            <table>
                <thead>
                    <tr>
                        <th>Data</th>
                        <th>Kategoria</th>
                        <th>Płatność</th>
                        <th>Kwota</th>
                        <th>Opis</th>
                    </tr>
                </thead>
                <tbody>
                    ${monthTransactions.map(t => `
                        <tr>
                            <td>${new Date(t.date).toLocaleDateString('pl-PL')}</td>
                            <td>${t.category}</td>
                            <td>${t.payment}</td>
                            <td>${t.amount} zł</td>
                            <td>${t.description}</td>
                        </tr>
                    `).join('')}
                </tbody>
            </table>
            
            <p style="margin-top: 50px; text-align: center; color: #999;">
                Wygenerowano: ${new Date().toLocaleString('pl-PL')}
            </p>
        </body>
        </html>
    `;
    
    const printWindow = window.open('', '_blank');
    printWindow.document.write(html);
    printWindow.document.close();
    setTimeout(() => printWindow.print(), 500);
}

// Pokaż kod backup
function showBackupCode() {
    const backupCode = document.getElementById('backupCode');
    const dataString = JSON.stringify(transactions);
    backupCode.value = dataString;
    backupCode.style.display = 'block';
    backupCode.select();
    
    showNotification('Skopiuj ten kod i zapisz w bezpiecznym miejscu!');
}

// Wyczyść wszystkie dane
function clearAllData() {
    if (confirm('Czy na pewno chcesz usunąć WSZYSTKIE dane?\nTej operacji nie można cofnąć!')) {
        if (confirm('Czy najpierw wyeksportować backup?')) {
            exportData();
            setTimeout(() => {
                transactions = [];
                saveTransactions();
                updateStats();
                displayTransactions();
                showNotification('Dane zostały wyczyszczone');
            }, 1000);
        } else {
            transactions = [];
            saveTransactions();
            updateStats();
            displayTransactions();
            showNotification('Dane zostały wyczyszczone');
        }
    }
}

// Automatyczny backup co 7 dni
function checkAutoBackupReminder() {
    const lastBackup = localStorage.getItem('lastBackupReminder');
    const now = new Date().getTime();
    const week = 7 * 24 * 60 * 60 * 1000; // 7 dni w milisekundach
    
    if (!lastBackup || now - parseInt(lastBackup) > week) {
        if (transactions.length > 0) {
            if (confirm('Minął tydzień od ostatniego przypomnienia o backupie.\nCzy chcesz teraz wyeksportować dane?')) {
                exportData();
            }
            localStorage.setItem('lastBackupReminder', now.toString());
        }
    }
}

// Sprawdź backup przy załadowaniu
setTimeout(checkAutoBackupReminder, 2000);
</script>

</body>
</html>
