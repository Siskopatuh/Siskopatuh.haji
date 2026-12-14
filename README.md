<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Informasi Dan Sertifikat Vaksin Jamaah Umrah</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background-color: #ffffff;
            color: #333333;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .container {
            width: 100%;
            max-width: 900px;
            background: #fff;
        }

        /* Header Merah */
        .header {
            background-color: #e60000;
            color: #ffffff;
            padding: 12px 20px;
            position: relative;
            text-align: center;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 65px;
        }

        .header-text h1 {
            font-size: 16px;
            font-weight: bold;
            margin-bottom: 4px;
        }

        .header-text p {
            font-size: 11px;
            font-style: italic;
            font-weight: normal;
        }

        .header-logo {
            position: absolute;
            right: 20px;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background-color: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            border: 2px solid #d4af37;
        }

        .header-logo img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* Bagian Utama (Konten) */
        .main-content {
            display: flex;
            margin-top: 15px;
            gap: 20px;
            align-items: flex-start;
        }

        /* Kolom Kiri: Foto & QR Code */
        .left-column {
            width: 160px;
            flex-shrink: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .photo-box {
            width: 145px;
            height: 185px;
            border: 1px solid #e0e0e0;
            background-color: #f9f9f9;
            margin-bottom: 15px;
            overflow: hidden;
        }

        .photo-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .qr-box {
            width: 135px;
            height: 135px;
        }

        .qr-box img {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        /* Kolom Kanan: Data Jamaah */
        .right-column {
            flex-grow: 1;
            font-size: 11.5px;
            line-height: 1.35;
        }

        .data-table {
            width: 100%;
            border-collapse: collapse;
        }

        .data-table td {
            vertical-align: top;
            padding: 3px 4px;
        }

        .label-col {
            width: 135px;
        }

        .label-id {
            font-weight: bold;
            color: #222;
            display: block;
        }

        .label-en {
            font-style: italic;
            color: #666;
            font-size: 10.5px;
            display: block;
        }

        .colon-col {
            width: 12px;
            font-weight: bold;
            text-align: center;
        }

        .value-col {
            font-weight: bold;
            color: #222;
        }

        .value-normal {
            font-weight: normal;
            color: #333;
        }

        /* Section Vaksin */
        .vaccine-section {
            margin-top: 8px;
            display: flex;
        }

        .vaccine-label {
            width: 147px;
            flex-shrink: 0;
        }

        .vaccine-content {
            flex-grow: 1;
            text-align: center;
            max-width: 240px;
        }

        .vaccine-title-id {
            font-weight: bold;
            font-size: 11.5px;
        }

        .vaccine-title-en {
            font-style: italic;
            font-size: 10.5px;
            color: #666;
            margin-bottom: 6px;
        }

        .no-image-box {
            width: 100%;
            height: 115px;
            border: 1px solid #f0f0f0;
            background-color: #fafafa;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Ikon Kamera Dicoret (SVG) */
        .no-camera-icon {
            width: 65px;
            height: 65px;
            opacity: 0.45;
        }

        /* Tabel PCR & BPJS */
        .bottom-table {
            width: 100%;
            margin-top: 12px;
            border-collapse: collapse;
        }

        .bottom-table th {
            text-align: left;
            padding: 4px;
            vertical-align: top;
        }

        .bottom-table th.center-align {
            text-align: center;
        }

        .bottom-table td {
            padding: 4px;
            vertical-align: top;
        }

        /* Footer */
        .footer {
            margin-top: 45px;
            text-align: center;
            font-size: 10px;
            color: #555555;
        }

        /* Responsif untuk layar HP */
        @media (max-width: 650px) {
            body {
                padding: 10px;
            }
            .header {
                padding: 10px 60px 10px 15px;
            }
            .header-text h1 {
                font-size: 13px;
            }
            .header-logo {
                width: 38px;
                height: 38px;
                right: 10px;
            }
            .main-content {
                gap: 12px;
            }
            .left-column {
                width: 110px;
            }
            .photo-box {
                width: 105px;
                height: 135px;
            }
            .qr-box {
                width: 100px;
                height: 100px;
            }
            .right-column {
                font-size: 10px;
            }
            .label-col {
                width: 95px;
            }
            .vaccine-label {
                width: 105px;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <!-- Header -->
    <div class="header">
        <div class="header-text">
            <h1>Informasi Dan Sertifikat Vaksin Jamaah Umrah</h1>
            <p>Umrah Pilgrim Information And Vaccine Certificates</p>
        </div>
        <div class="header-logo">
            <!-- Ganti src dengan URL/path logo instansi -->
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/National_emblem_of_Indonesia_Garuda_Pancasila.svg/200px-National_emblem_of_Indonesia_Garuda_Pancasila.svg.png" alt="Logo">
        </div>
    </div>

    <!-- Konten Utama -->
    <div class="main-content">
        <!-- Kolom Kiri (Foto & QR) -->
        <div class="left-column">
            <div class="photo-box">
                <!-- Ganti src dengan path foto jamaah -->
                <img src="https://via.placeholder.com/145x185.png?text=Foto+Jamaah" alt="Foto Jamaah">
            </div>
            <div class="qr-box">
                <!-- QR Code otomatis disesuaikan dengan Nomor Porsi & Paspor baru -->
                <img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=EDNEEB-Y0391946" alt="QR Code">
            </div>
        </div>

        <!-- Kolom Kanan (Biodata & Info) -->
        <div class="right-column">
            <table class="data-table">
                <tr>
                    <td class="label-col">
                        <span class="label-id">Nomor Porsi Umrah</span>
                        <span class="label-en">Umrah ID</span>
                    </td>
                    <td class="colon-col">:</td>
                    <td class="value-col" colspan="2">EDNEEB</td>
                </tr>
                <tr>
                    <td class="label-col">
                        <span class="label-id">Nama</span>
                        <span class="label-en">Name</span>
                    </td>
                    <td class="colon-col">:</td>
                    <td class="value-col" colspan="2">RIZKI HIDAYATULLAH</td>
                </tr>
                <tr>
                    <td class="label-col">
                        <span class="label-id">No Paspor</span>
                        <span class="label-en">Passport</span>
                    </td>
                    <td class="colon-col">:</td>
                    <td class="value-col" colspan="2">Y0391946</td>
                </tr>
                <tr>
                    <td class="label-col">
                        <span class="label-id">PPIU</span>
                        <span class="label-en">Travel Agent</span>
                    </td>
                    <td class="colon-col">:</td>
                    <td class="value-col" colspan="2">PT. ELTEYBA MEDINA FAUZANA</td>
                </tr>
                <tr>
                    <td class="label-col">
                        <span class="label-id">Hotel</span>
                        <span class="label-en">Hotel</span>
                    </td>
                    <td class="colon-col"></td>
                    <td class="value-normal">
                        Zaha Al Madina Hotel<br>
                        Mahd Al Resala 1 Hotel
                    </td>
                    <td class="value-normal">
                        MADINAH, 19/12/2026 - 21/12/2026<br>
                        MAKKAH, 22/12/2026 - 26/12/2026
                    </td>
                </tr>
            </table>

            <!-- Bagian Sertifikat Vaksin -->
            <div class="vaccine-section">
                <div class="vaccine-label">
                    <span class="label-id">Sertifikat Vaksin</span>
                    <span class="label-en">Vaccine Certificate</span>
                </div>
                <div class="vaccine-content">
                    <div class="vaccine-title-id">Vaksin Pertama</div>
                    <div class="vaccine-title-en">First Vaccine Certificate</div>
                    <div class="no-image-box">
                        <!-- Ikon Kamera Dicoret -->
                        <svg class="no-camera-icon" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <circle cx="32" cy="32" r="28" stroke="#666666" stroke-width="4"/>
                            <line x1="13" y1="13" x2="51" y2="51" stroke="#666666" stroke-width="4"/>
                            <path d="M22 23H26L28 20H36L38 23H42C43.6569 23 45 24.3431 45 26V40C45 41.6569 43.6569 43 42 43H22C20.3431 43 19 41.6569 19 40V26C19 24.3431 20.3431 23 22 23Z" stroke="#666666" stroke-width="2.5"/>
                            <circle cx="32" cy="33" r="5" stroke="#666666" stroke-width="2.5"/>
                        </svg>
                    </div>
                </div>
            </div>

            <!-- Tabel Hasil Tes PCR & BPJS -->
            <table class="bottom-table">
                <tr>
                    <th style="width: 135px;">
                        <span class="label-id">Hasil Tes PCR</span>
                        <span class="label-en">PCR Test Result</span>
                    </th>
                    <th style="width: 12px;"></th>
                    <th class="center-align">
                        <span class="label-id">Hasil</span>
                        <span class="label-en">Result</span>
                    </th>
                    <th class="center-align">
                        <span class="label-id">Laboratorium</span>
                        <span class="label-en">Laboratory</span>
                    </th>
                    <th class="center-align">
                        <span class="label-id">Tanggal Tes</span>
                        <span class="label-en">Tes Date</span>
                    </th>
                </tr>
                <tr>
                    <td>
                        <span class="label-id">BPJS Kesehatan</span>
                        <span class="label-en">BPJS Kesehatan</span>
                    </td>
                    <td class="colon-col">:</td>
                    <td colspan="3"></td>
                </tr>
                <tr>
                    <td>
                        <span class="label-id">BPJS Segmen</span>
                        <span class="label-en">BPJS Segment</span>
                    </td>
                    <td class="colon-col">:</td>
                    <td colspan="3"></td>
                </tr>
            </table>
        </div>
    </div>

    <!-- Footer -->
    <div class="footer">
        &copy; Copyright 2026 Kementerian Haji Dan Umrah RI
    </div>
</div>

</body>
</html>
