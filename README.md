<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Wix Security Alert: Critical Security Breach Detected</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: linear-gradient(135deg, #fff 0%, #f5f7fa 70%, #fff 100%);
      color: #222;
      min-height: 100vh;
    }
    .alert-banner {
      background: linear-gradient(90deg, #c62828, #e53935, #c62828);
      color: #fff;
      padding: 16px;
      text-align: center;
      font-weight: bold;
      font-size: 20px;
      letter-spacing: 1px;
      border-bottom: 3px solid #fff;
      box-shadow: 0 2px 12px rgba(198,40,40,0.17);
    }
    .header {
      background: #fff;
      text-align: center;
      padding: 40px 16px 24px;
      border-bottom: 3px solid #c62828;
    }
    .header img {
      width: 60px;
      margin-bottom: 12px;
    }
    .header h1 {
      font-size: 32px;
      color: #c62828;
      margin-bottom: 8px;
      font-weight: 700;
      letter-spacing: 1.2px;
    }
    .subtitle {
      font-size: 18px;
      color: #e53935;
      margin-top: 8px;
      margin-bottom: 0;
      letter-spacing: .5px;
    }
    .container {
      max-width: 800px;
      margin: 30px auto;
      padding: 0 16px;
    }
    .warning-box {
      background: #fff;
      border: 2px solid #c62828;
      border-radius: 10px;
      padding: 28px;
      margin-bottom: 32px;
      box-shadow: 0 0 30px rgba(198,40,40,0.07);
    }
    .warning-box h2 {
      color: #c62828;
      font-size: 24px;
      margin-bottom: 18px;
      text-transform: uppercase;
      border-bottom: 1px solid #e53935;
      padding-bottom: 6px;
      font-weight: 600;
    }
    .warning-box p {
      line-height: 1.75;
      font-size: 17px;
      margin-bottom: 14px;
    }
    .critical-info {
      background: #ffebee;
      border-left: 4px solid #c62828;
      padding: 18px;
      margin: 16px 0 20px;
      font-size: 17px;
      font-weight: 500;
      color: #b71c1c;
    }
    .vulnerability-list {
      background: #fff;
      border: 2px dashed #e53935;
      padding: 22px;
      margin: 24px 0;
      border-radius: 8px;
    }
    .vulnerability-list h3 {
      color: #e53935;
      margin-bottom: 14px;
      font-size: 20px;
      font-weight: 600;
    }
    .vulnerability-list ul {
      list-style: none;
      padding-left: 0;
      font-size: 16px;
    }
    .vulnerability-list li {
      padding: 10px 0;
      margin: 8px 0;
      border-left: 4px solid #e53935;
      background: #fff;
      color: #b71c1c;
      font-weight: 500;
    }
    .vulnerability-list li::before {
      content: '• ';
      color: #c62828;
      font-weight: bold;
      margin-right: 5px;
    }
    .countdown {
      background: #fff;
      border: 2px solid #c62828;
      padding: 20px;
      text-align: center;
      font-size: 22px;
      margin: 28px 0;
      border-radius: 8px;
      color: #c62828;
      font-weight: 600;
    }
    .countdown-timer {
      font-size: 36px;
      color: #c62828;
      font-weight: bold;
      margin: 8px 0;
      letter-spacing: 2px;
    }
    .action-required {
      background: linear-gradient(135deg, #e53935, #c62828 70%);
      padding: 28px;
      text-align: center;
      border-radius: 10px;
      margin: 28px 0;
      box-shadow: 0 6px 24px rgba(198,40,40,0.13);
      color: #fff;
    }
    .action-required h2 {
      font-size: 28px;
      margin-bottom: 16px;
      text-transform: uppercase;
      letter-spacing: 1px;
      font-weight: 700;
    }
    .action-button {
      display: inline-block;
      background: #fff;
      color: #c62828;
      padding: 14px 34px;
      text-decoration: none;
      font-weight: bold;
      font-size: 18px;
      border-radius: 8px;
      margin: 14px 12px;
      transition: all 0.22s;
      border: 2px solid #c62828;
      text-transform: uppercase;
      cursor: pointer;
      letter-spacing: 1px;
    }
    .action-button:hover {
      background: #c62828;
      color: #fff;
      transform: scale(1.06);
      box-shadow: 0 0 18px rgba(198,40,40,0.13);
    }
    .iframe-container {
      border: 2px solid #e53935;
      margin: 24px 0;
      border-radius: 10px;
      overflow: hidden;
      background: #fff;
      box-shadow: 0 2px 24px rgba(198,40,40,0.09);
    }
    .iframe-label {
      background: #e53935;
      color: #fff;
      padding: 13px;
      text-align: center;
      font-weight: bold;
      font-size: 18px;
      text-transform: uppercase;
      letter-spacing: .5px;
    }
    iframe {
      width: 100%;
      height: 480px;
      border: none;
      display: block;
      background: #fafafa;
    }
    .legal-warning {
      background: #fff3e0;
      border: 2px solid #e53935;
      padding: 18px;
      margin: 28px 0;
      border-radius: 8px;
      color: #444;
    }
    .legal-warning h3 {
      color: #e53935;
      font-size: 20px;
      margin-bottom: 10px;
      font-weight: 600;
    }
    code {
      background: #e3f3ff;
      padding: 3px 8px;
      border-radius: 4px;
      color: #1565c0;
      font-family: 'Courier New', monospace;
    }
    .blink {
      animation: pulse 0.8s infinite;
    }
    footer {
      background: #fff;
      padding: 22px;
      text-align: center;
      margin-top: 40px;
      border-top: 2px solid #c62828;
      color: #888;
      font-size: 15px;
    }
    @media (max-width: 768px) {
      .header h1 { font-size: 22px; }
      .countdown-timer { font-size: 24px; }
      .action-button { padding: 12px 20px; font-size: 15px; }
      .container { padding: 0 8px; }
    }
  </style>
</head>
<body>
  <div class="alert-banner">
    🚨 CRITICAL SECURITY BREACH DETECTED – ACTION REQUIRED 🚨
  </div>
  <div class="header">
    <img src="https://www.trandyblue.com 
/media/3b3d61c6e0e3427c8688c8e4c3e34d18.png/v1/fill/w_60,h_60,al_c,q_85,usm_0.66_1.00_0.01/3b3d61c6e0e3427c8688c8e4c3e34d18.webp" alt="Wix Logo">
    <h1>Wix Security Desk — Final Warning Notice</h1>
    <p class="subtitle">Your Website Has Been Compromised — Customer Data at Risk</p>
  </div>
  <div class="container">
    <div class="warning-box">
      <h2>Critical Security Vulnerability Detected</h2>
      <p>
        <strong>Domain:</strong> <code>southlandfisheries.com</code><br>
        <strong>Status:</strong> <span style="color: #c62828; font-weight: bold;">FLAGGED – HIGH RISK</span><br>
        <strong>Threat Level:</strong> <span style="color: #c62828; font-weight: bold;">CRITICAL</span><br>
        <strong>Detection Date:</strong> <span id="currentDate"></span>
      </p>
      <div class="critical-info">
        ⚠ <strong>THIS IS YOUR FINAL WARNING</strong> ⚠<br><br>
        Your website <strong>southlandfisheries.com</strong> is vulnerable to clickjacking and frame-based exploits that could compromise customer data, payment information, and login credentials.
      </div>
      <p>
        As demonstrated below, your site can be loaded in an external iframe, making it susceptible to:
      </p>
      <ul style="list-style: none; padding-left: 20px; line-height: 2;">
        <li>Credit card numbers and CVV codes</li>
        <li>Login credentials (usernames & passwords)</li>
        <li>Personal identification information</li>
        <li>Shipping addresses and contact details</li>
        <li>Order history and purchase patterns</li>
      </ul>
    </div>
    <div class="vulnerability-list">
      <h3>Identified Security Vulnerabilities</h3>
      <ul>
        <li><strong>Missing X-Frame-Options Header</strong> – Allows your site to be embedded anywhere</li>
        <li><strong>No Content-Security-Policy</strong> – No frame-ancestors protection implemented</li>
        <li><strong>Clickjacking Vulnerability</strong> – Users can be tricked into clicking hidden elements</li>
        <li><strong>Session Hijacking Risk</strong> – Authentication tokens can be intercepted</li>
        <li><strong>Phishing Attack Vector</strong> – Your site may be used in scam operations</li>
        <li><strong>Data Exfiltration Exposure</strong> – Customer data can be silently captured</li>
      </ul>
    </div>
    <div class="countdown">
      ⏰ Time Until Public Disclosure:<br>
      <span class="countdown-timer" id="timer">48:00:00</span>
      <div style="font-size:15px; margin-top:6px;">Your site details will be reported to relevant authorities</div>
    </div>
    <div class="legal-warning">
      <h3>Legal Liability Notice</h3>
      <p>
        As a Wix site owner, you are responsible for implementing adequate security measures. Failure to implement basic frame-busting protections is a violation of Wix’s Terms of Use and applicable data protection laws.
      </p>
      <p style="margin-top: 12px;">
        <strong class="blink">YOU MAY BE HELD LIABLE</strong> for any customer data breaches, fraudulent transactions, or identity theft resulting from this vulnerability. This includes but is not limited to:
      </p>
      <ul style="margin-top: 8px; line-height: 1.7;">
        <li>Financial damages to affected customers</li>
        <li>Legal fees and regulatory fines (GDPR, PCI-DSS violations)</li>
        <li>Reputation damage and loss of customer trust</li>
        <li>Potential platform suspension or ban</li>
      </ul>
      <p style="margin-top: 12px; font-weight: bold; color: #c62828;">
        Immediate action is required to restore compliance and protect your business.
      </p>
    </div>
    <div class="iframe-container">
      <div class="iframe-label">
        LIVE DEMONSTRATION: YOUR VULNERABLE WEBSITE EMBEDDED BELOW
      </div>
      <iframe src="http://southlandfisheries.com"></iframe>
    </div>
    <div class="action-required">
      <h2>Immediate Action Required</h2>
      <p style="font-size: 18px; margin-bottom: 22px;">
        Please resolve this security issue within <strong>48 hours</strong> to protect your customers and avoid legal consequences.
      </p>
      <a href="#" class="action-button" onclick="window.location.href='mailto:help.cloudflare@outlook.com?subject=Wix Security Breach Resolution&body=I need urgent assistance resolving clickjacking vulnerability for southlandfisheries.com.'; return false;">
        Contact Cloudflare Support
      </a>
      <a href="#" class="action-button" onclick="alert('Document the security steps taken and report back to Wix Compliance Desk.'); return false;">
        Report Resolution
      </a>
      <p style="margin-top: 22px; font-size: 16px;">
        <strong>Required Security Headers:</strong><br>
        <code>X-Frame-Options: SAMEORIGIN</code><br>
        <code>Content-Security-Policy: frame-ancestors 'self'</code>
      </p>
    </div>
    <div class="warning-box">
      <h2>Required Actions Checklist</h2>
      <p>To resolve this critical security issue, you must:</p>
      <ol style="line-height: 2; margin-left: 20px; margin-top: 15px;">
        <li>Contact your hosting provider or web developer <strong>immediately</strong></li>
        <li>Implement X-Frame-Options or CSP frame-ancestors headers</li>
        <li>Test your site using frame-busting verification tools</li>
        <li>Submit compliance documentation to Wix Compliance Desk</li>
        <li>Schedule a security audit within 7 days</li>
      </ol>
      <p style="margin-top: 18px; color: #e53935;">
        <strong>Failure to comply may result in:</strong> Platform removal, customer notification of breach, and report to authorities (FTC, ICO, etc.)
      </p>
    </div>
  </div>
  <footer>
    <p>
      This is an automated security alert generated by Wix Security Compliance System.<br>
      Reference ID: <code id="refId"></code><br>
      <strong style="color: #c62828;">DO NOT IGNORE THIS WARNING</strong>
    </p>
  </footer>
  <script>
    // Set current date
    document.getElementById('currentDate').textContent = new Date().toLocaleDateString('en-US', {
      year: 'numeric',
      month: 'long',
      day: 'numeric'
    });
    // Countdown timer
    let hours = 48, minutes = 0, seconds = 0;
    setInterval(() => {
      seconds--;
      if (seconds < 0) { seconds = 59; minutes--; }
      if (minutes < 0) { minutes = 59; hours--; }
      if (hours < 0) { hours = 0; minutes = 0; seconds = 0; }
      document.getElementById('timer').textContent =
        String(hours).padStart(2, '0') + ':' +
        String(minutes).padStart(2, '0') + ':' +
        String(seconds).padStart(2, '0');
    }, 1000);
    // Reference ID
    document.getElementById('refId').textContent =
      'WIX-SEC-' + Math.random().toString(36).substr(2, 9).toUpperCase();
  </script>
</body>
</html>
