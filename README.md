html_content_updated = """<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Data Capturing & Accuracy Assessment</title>
    <style>
        :root {
            --primary: #1F4E78;
            --primary-dark: #143350;
            --bg-gray: #f4f7f9;
            --card-bg: #ffffff;
            --text-dark: #2c3e50;
            --border-color: #dcdfe6;
            --pass-color: #27ae60;
            --fail-color: #c0392b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-gray);
            color: var(--text-dark);
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            background-color: var(--primary);
            color: white;
            padding: 24px 32px;
            border-radius: 8px 8px 0 0;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        header h1 { margin: 0 0 8px 0; font-size: 26px; }
        header p { margin: 0; opacity: 0.9; font-size: 14px; }

        .card {
            background-color: var(--card-bg);
            padding: 24px;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            margin-bottom: 24px;
        }

        .section-title {
            font-size: 18px;
            font-weight: 700;
            color: var(--primary);
            border-bottom: 2px solid var(--primary);
            padding-bottom: 6px;
            margin-top: 24px;
            margin-bottom: 16px;
        }

        .script-box {
            background-color: #eef4f8;
            border-left: 4px solid var(--primary);
            padding: 16px;
            border-radius: 4px;
            font-size: 14px;
            line-height: 1.6;
            margin-bottom: 24px;
        }

        .candidate-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 16px;
            margin-bottom: 24px;
            background-color: #f8fafc;
            padding: 16px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 16px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        .form-group.full-width { grid-column: 1 / -1; }

        label {
            font-size: 13px;
            font-weight: 600;
            margin-bottom: 6px;
            color: #4a5568;
        }

        input[type="text"], input[type="date"], select, textarea {
            padding: 10px 12px;
            border: 1px solid var(--border-color);
            border-radius: 4px;
            font-size: 14px;
        }

        textarea { resize: vertical; min-height: 80px; }

        .btn-group {
            display: flex;
            gap: 12px;
            margin-top: 24px;
            flex-wrap: wrap;
        }

        .btn-submit {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 14px 28px;
            font-size: 16px;
            font-weight: 600;
            border-radius: 6px;
            cursor: pointer;
            flex: 2;
            min-width: 200px;
        }

        .btn-submit:hover { background-color: var(--primary-dark); }

        .btn-export {
            background-color: #27ae60;
            color: white;
            border: none;
            padding: 14px 24px;
            font-size: 15px;
            font-weight: 600;
            border-radius: 6px;
            cursor: pointer;
            flex: 1;
            min-width: 160px;
            display: none;
        }

        .btn-export:hover { background-color: #1e8449; }

        .btn-print {
            background-color: #7f8c8d;
            color: white;
            border: none;
            padding: 14px 24px;
            font-size: 15px;
            font-weight: 600;
            border-radius: 6px;
            cursor: pointer;
            flex: 1;
            min-width: 160px;
            display: none;
        }

        .btn-print:hover { background-color: #626567; }

        #resultsSection { display: none; margin-top: 32px; }

        .kpi-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 16px;
            margin-bottom: 24px;
        }

        .kpi-card {
            background: #f8fafc;
            padding: 20px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            text-align: center;
        }

        .kpi-card .number { font-size: 32px; font-weight: 800; margin-top: 8px; }
        .kpi-card.pass .number { color: var(--pass-color); }
        .kpi-card.fail .number { color: var(--fail-color); }

        table { width: 100%; border-collapse: collapse; margin-top: 16px; font-size: 14px; }
        th, td { padding: 12px 14px; text-align: left; border-bottom: 1px solid var(--border-color); }
        th { background-color: var(--primary); color: white; }
        tr:nth-child(even) { background-color: #f8fafc; }

        .badge { display: inline-block; padding: 4px 8px; border-radius: 4px; font-weight: 600; font-size: 12px; }
        .badge.pass { background-color: #e2efda; color: #27ae60; }
        .badge.fail { background-color: #fce4d6; color: #c0392b; }

        @media print {
            .script-box, .btn-group, form { display: none !important; }
            #resultsSection { display: block !important; }
            body { background: #fff; padding: 0; }
            .card { box-shadow: none; padding: 0; }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Data Capturing Candidate Assessment</h1>
        <p>Instructions: Read the source scenario script and accurately capture all fields into the form below.</p>
    </header>

    <div class="card">
        <div class="candidate-info">
            <div class="form-group">
                <label>Candidate Full Name:</label>
                <input type="text" id="candidateName" placeholder="Enter full name">
            </div>
            <div class="form-group">
                <label>Candidate Email:</label>
                <input type="text" id="candidateEmail" placeholder="Enter email">
            </div>
        </div>

        <div class="section-title">Source Data Script</div>
        <div class="script-box">
            <strong>ORDER PLACEMENT:</strong><br>
            Account Number: Private Account – PA458921 | Contact Person: Samantha Daniels | Contact: 082 765 4319<br>
            Product 1: Defy 15kg Top Loader Washing Machine (DTL1500)<br>
            Product 2: Defy 9kg Tumble Dryer (DTD900)<br>
            Delivery Date: 12 August 2026<br>
            Notes: Customer requested delivery between 09:00 and 12:00. Please call 30 minutes before arrival. Delivery to the back entrance.<br><br>
            <strong>CUSTOMER COMPLAINT:</strong><br>
            Store Location: Makro Montague Gardens | Consumer Name: Michael Jacobs | Contact: 072 618 9054<br>
            Housekeeper Number (Lily): 081 442 1187 | Email: michael.jacobs@email.com<br>
            Visited Date: 28 July 2026 | Delivery Date: 30 July 2026<br>
            Arrangement Structure: Delivery and installation of washing machine and tumble dryer.<br>
            Refund Required: No | Exchange Required: Yes | Manager: Andrew Petersen<br>
            Details: The customer received the washing machine in good condition; however, the tumble dryer arrived with a dent on the left-hand side panel. The delivery team advised the customer to report the damage to the store immediately. The customer is satisfied with the washing machine and would like to keep it but requests an exchange for the damaged tumble dryer. The customer has asked for the replacement to be delivered as soon as possible and requested a confirmation call before delivery. The packaging is still available, and the damaged unit has not been used.
        </div>

        <form id="assessmentForm">
            <div class="section-title">1. Order Placement Form</div>
            <div class="form-grid">
                <div class="form-group"><label>Account Number:</label><input type="text" id="accNumber"></div>
                <div class="form-group"><label>Contact Person:</label><input type="text" id="contactPerson"></div>
                <div class="form-group"><label>Customer Contact Number:</label><input type="text" id="contactNum"></div>
                <div class="form-group"><label>Product 1 Name:</label><input type="text" id="p1Name"></div>
                <div class="form-group"><label>Product 1 Code:</label><input type="text" id="p1Code"></div>
                <div class="form-group"><label>Product 2 Name:</label><input type="text" id="p2Name"></div>
                <div class="form-group"><label>Product 2 Code:</label><input type="text" id="p2Code"></div>
                <div class="form-group"><label>Delivery Date:</label><input type="date" id="delDate"></div>
                <div class="form-group full-width"><label>Delivery Notes:</label><textarea id="delNotes"></textarea></div>
            </div>

            <div class="section-title">2. Customer Complaint Form</div>
            <div class="form-grid">
                <div class="form-group"><label>Store Location:</label><input type="text" id="storeLoc"></div>
                <div class="form-group"><label>Consumer Name:</label><input type="text" id="consumerName"></div>
                <div class="form-group"><label>Consumer Contact Number:</label><input type="text" id="consumerNum"></div>
                <div class="form-group"><label>Housekeeper Number (Lily):</label><input type="text" id="housekeeperNum"></div>
                <div class="form-group"><label>Email Address:</label><input type="text" id="consumerEmail"></div>
                <div class="form-group"><label>Date Visited Store:</label><input type="date" id="visitedDate"></div>
                <div class="form-group"><label>Date Delivered:</label><input type="date" id="deliveredDate"></div>
                <div class="form-group"><label>Arrangement Structure:</label><input type="text" id="arrStructure"></div>
                <div class="form-group"><label>Refund Required?</label><select id="refundReq"><option value="">-- Select --</option><option value="Yes">Yes</option><option value="No">No</option></select></div>
                <div class="form-group"><label>Exchange Required?</label><select id="exchangeReq"><option value="">-- Select --</option><option value="Yes">Yes</option><option value="No">No</option></select></div>
                <div class="form-group"><label>Manager's Name:</label><input type="text" id="managerName"></div>
                <div class="form-group full-width"><label>Details on Complaint:</label><textarea id="complaintDetails"></textarea></div>
            </div>

            <div class="btn-group">
                <button type="button" class="btn-submit" onclick="gradeAssessment()">Submit Assessment & Calculate Score</button>
                <button type="button" class="btn-export" id="btnExport" onclick="exportToCSV()">💾 Save Results to CSV</button>
                <button type="button" class="btn-print" id="btnPrint" onclick="window.print()">🖨️ Print / Save as PDF</button>
            </div>
        </form>

        <div id="resultsSection">
            <div class="section-title">Assessment Evaluation Results</div>
            <div class="kpi-container">
                <div class="kpi-card"><div>Total Score</div><div class="number" id="scoreDisplay">0 / 21</div></div>
                <div class="kpi-card"><div>Percentage</div><div class="number" id="percentDisplay">0%</div></div>
                <div class="kpi-card" id="kpiStatusCard"><div>Status</div><div class="number" id="statusDisplay">FAIL</div></div>
            </div>
            <table>
                <thead>
                    <tr><th>#</th><th>Field Name</th><th>Expected Answer</th><th>Candidate Input</th><th>Score</th><th>Status</th></tr>
                </thead>
                <tbody id="resultsTableBody"></tbody>
            </table>
        </div>
    </div>
</div>

<script>
    const masterKey = {
        accNumber: "PA458921",
        contactPerson: "Samantha Daniels",
        contactNum: "0827654319",
        p1Name: "Defy 15kg Top Loader Washing Machine",
        p1Code: "DTL1500",
        p2Name: "Defy 9kg Tumble Dryer",
        p2Code: "DTD900",
        delDate: "2026-08-12",
        delNotes: "Customer requested delivery between 09:00 and 12:00. Please call 30 minutes before arrival. Delivery to the back entrance.",
        storeLoc: "Makro Montague Gardens",
        consumerName: "Michael Jacobs",
        consumerNum: "0726189054",
        housekeeperNum: "0814421187",
        consumerEmail: "michael.jacobs@email.com",
        visitedDate: "2026-07-28",
        deliveredDate: "2026-07-30",
        arrStructure: "Delivery and installation of washing machine and tumble dryer.",
        refundReq: "No",
        exchangeReq: "Yes",
        managerName: "Andrew Petersen",
        complaintDetails: "The customer received the washing machine in good condition; however, the tumble dryer arrived with a dent on the left-hand side panel. The delivery team advised the customer to report the damage to the store immediately. The customer is satisfied with the washing machine and would like to keep it but requests an exchange for the damaged tumble dryer. The customer has asked for the replacement to be delivered as soon as possible and requested a confirmation call before delivery. The packaging is still available, and the damaged unit has not been used."
    };

    const fieldLabels = {
        accNumber: "Account Number", contactPerson: "Contact Person", contactNum: "Customer Contact Number",
        p1Name: "Product 1 Name", p1Code: "Product 1 Code", p2Name: "Product 2 Name", p2Code: "Product 2 Code",
        delDate: "Delivery Date", delNotes: "Delivery Notes", storeLoc: "Store Location", consumerName: "Consumer Name",
        consumerNum: "Consumer Contact Number", housekeeperNum: "Housekeeper Number", consumerEmail: "Email Address",
        visitedDate: "Visited Date", deliveredDate: "Delivered Date", arrStructure: "Arrangement Structure",
        refundReq: "Refund Required", exchangeReq: "Exchange Required", managerName: "Manager's Name", complaintDetails: "Complaint Details"
    };

    let evaluationResults = [];

    function cleanString(str) {
        return str ? str.toString().replace(/[^a-zA-Z0-9]/g, "").toLowerCase() : "";
    }

    function gradeAssessment() {
        let score = 0, total = Object.keys(masterKey).length, html = "", idx = 1;
        evaluationResults = [];

        const candidateName = document.getElementById("candidateName").value.trim() || "Candidate";
        const candidateEmail = document.getElementById("candidateEmail").value.trim() || "N/A";

        for (let key in masterKey) {
            let candidateVal = document.getElementById(key).value.trim();
            let masterVal = masterKey[key];
            let isCorrect = cleanString(candidateVal) === cleanString(masterVal);
            if (isCorrect) score++;

            evaluationResults.push({
                index: idx,
                field: fieldLabels[key],
                expected: masterVal,
                captured: candidateVal,
                score: isCorrect ? 1 : 0,
                status: isCorrect ? "MATCH" : "MISMATCH"
            });

            html += `<tr>
                <td>${idx++}</td><td><strong>${fieldLabels[key]}</strong></td><td>${masterVal}</td>
                <td>${candidateVal || "<em>[Empty]</em>"}</td><td>${isCorrect ? "1 / 1" : "0 / 1"}</td>
                <td><span class="badge ${isCorrect ? 'pass' : 'fail'}">${isCorrect ? 'MATCH' : 'MISMATCH'}</span></td>
            </tr>`;
        }

        let percentage = (score / total) * 100;
        let isPass = percentage >= 85;

        document.getElementById("resultsTableBody").innerHTML = html;
        document.getElementById("scoreDisplay").innerText = `${score} / ${total}`;
        document.getElementById("percentDisplay").innerText = `${percentage.toFixed(1)}%`;
        document.getElementById("statusDisplay").innerText = isPass ? "PASS" : "FAIL";
        document.getElementById("kpiStatusCard").className = `kpi-card ${isPass ? 'pass' : 'fail'}`;
        document.getElementById("resultsSection").style.display = "block";
        
        document.getElementById("btnExport").style.display = "block";
        document.getElementById("btnPrint").style.display = "block";
        
        document.getElementById("resultsSection").scrollIntoView({ behavior: 'smooth' });
    }

    function exportToCSV() {
        const candidateName = document.getElementById("candidateName").value.trim() || "Candidate";
        let csvContent = "data:text/csv;charset=utf-8,";
        
        csvContent += `Candidate Name,${candidateName}\n`;
        csvContent += `Candidate Email,${document.getElementById("candidateEmail").value.trim()}\n`;
        csvContent += `Total Score,${document.getElementById("scoreDisplay").innerText}\n`;
        csvContent += `Percentage,${document.getElementById("percentDisplay").innerText}\n`;
        csvContent += `Status,${document.getElementById("statusDisplay").innerText}\n\n`;
        
        csvContent += "#,Field Name,Expected Value,Candidate Input,Score,Status\n";

        evaluationResults.forEach(r => {
            let cleanCaptured = `"${r.captured.replace(/"/g, '""')}"`;
            let cleanExpected = `"${r.expected.replace(/"/g, '""')}"`;
            csvContent += `${r.index},"${r.field}",${cleanExpected},${cleanCaptured},${r.score},${r.status}\n`;
        });

        const encodedUri = encodeURI(csvContent);
        const link = document.createElement("a");
        link.setAttribute("href", encodedUri);
        link.setAttribute("download", `Assessment_Result_${candidateName.replace(/\s+/g, '_')}.csv`);
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    }
</script>
</body>
</html>
"""

with open("Engen_Data_Capturing_Assessment.html", "w", encoding="utf-8") as f:
    f.write(html_content_updated)

print("Updated HTML assessment with export functionality.")# ryanlodewyk.github.io
Forms
