<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
  <title>Machocho Ndakwa Asad | Freelance Hub - AI Free & Consultancy</title>
  <!-- Google Fonts & simple CSS reset -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Font Awesome 6 (free icons) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: #f4f9fe;
      color: #1a2c3e;
      line-height: 1.5;
      padding: 2rem 1.5rem;
    }

    .container {
      max-width: 1400px;
      margin: 0 auto;
    }

    /* grid layouts */
    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
    }

    @media (max-width: 950px) {
      .grid-2 {
        grid-template-columns: 1fr;
        gap: 1.8rem;
      }
      body {
        padding: 1.2rem;
      }
    }

    /* cards style */
    .profile-card, .form-card, .tickets-card, .consult-card {
      background: white;
      border-radius: 32px;
      padding: 1.8rem 2rem;
      box-shadow: 0 12px 28px -8px rgba(0,0,0,0.05);
      transition: 0.2s;
      margin-bottom: 2rem;
    }

    .name-title h1 {
      font-size: 2.2rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      background: linear-gradient(135deg, #1f3b4c, #2c7da0);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
    }

    .badge-contact {
      display: flex;
      flex-wrap: wrap;
      gap: 1.2rem;
      margin: 1.2rem 0 1rem;
      background: #f0f6fb;
      padding: 1rem 1.5rem;
      border-radius: 80px;
    }

    .contact-item {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.95rem;
      font-weight: 600;
      color: #1e4663;
    }

    .contact-item i {
      width: 28px;
      font-size: 1.2rem;
      color: #2c7da0;
    }

    .contact-item a {
      color: #1e4663;
      text-decoration: none;
      border-bottom: 1px dashed #8bb3c9;
    }

    .contact-item a:hover {
      color: #0f5b7a;
    }

    .summary h3, .experience h3, .guarantee h3, .consult-card h3 {
      font-size: 1.3rem;
      font-weight: 700;
      margin-bottom: 0.75rem;
      border-left: 5px solid #2c7da0;
      padding-left: 14px;
    }

    .guarantee {
      background: #eef4fa;
      padding: 1rem 1.5rem;
      border-radius: 24px;
      margin: 1.2rem 0;
    }

    .guarantee-badge {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      margin-top: 0.8rem;
    }

    .guarantee-badge span {
      background: white;
      padding: 0.45rem 1.2rem;
      border-radius: 40px;
      font-size: 0.8rem;
      font-weight: 700;
      color: #1a5d7a;
      box-shadow: 0 1px 3px rgba(0,0,0,0.05);
    }

    .pricing-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 1.2rem;
      margin: 1.5rem 0 0.5rem;
    }

    .price-card {
      background: white;
      border-radius: 24px;
      padding: 1rem 1.2rem;
      flex: 1;
      min-width: 180px;
      border: 1px solid #e2edf2;
      box-shadow: 0 4px 10px rgba(0,0,0,0.02);
    }

    .price-card h4 {
      font-size: 1.1rem;
      font-weight: 800;
      margin-bottom: 0.6rem;
      color: #1f4e6e;
    }

    .price-card p {
      font-size: 0.85rem;
      color: #2c4c6c;
    }

    .price-card .price {
      font-weight: 800;
      font-size: 1.2rem;
      color: #155f7c;
      margin: 0.5rem 0;
    }

    .lang {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem;
      margin-top: 0.8rem;
    }

    .lang span {
      background: #e9f0f5;
      padding: 0.3rem 1rem;
      border-radius: 40px;
      font-size: 0.8rem;
      font-weight: 500;
    }

    .btn {
      background: #1f5e7e;
      color: white;
      border: none;
      padding: 0.7rem 1.5rem;
      border-radius: 40px;
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      transition: 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .btn-outline {
      background: transparent;
      border: 1px solid #cbd5e1;
      color: #2c5a6e;
    }

    button:hover {
      background: #0f4b66;
      transform: translateY(-1px);
    }

    /* ticket list */
    .ticket-list {
      max-height: 460px;
      overflow-y: auto;
      padding-right: 6px;
    }

    .ticket-item {
      background: #fefefe;
      border-radius: 24px;
      padding: 1rem 1.2rem;
      margin-bottom: 1rem;
      border: 1px solid #e4edf2;
    }

    .ticket-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 0.5rem;
    }

    .ticket-title {
      font-weight: 800;
      font-size: 1rem;
    }

    .ticket-type {
      padding: 0.2rem 0.7rem;
      border-radius: 30px;
      font-size: 0.7rem;
      font-weight: 700;
    }

    .ticket-type.issue {
      background: #ffe2cf;
      color: #b45309;
    }

    .ticket-type.assignment {
      background: #d9f0ec;
      color: #166534;
    }

    .delete-ticket {
      background: none;
      border: none;
      color: #b91c1c;
      cursor: pointer;
      font-size: 0.8rem;
    }

    .empty-msg {
      text-align: center;
      padding: 2rem;
      color: #90a4bc;
    }

    .footer-note {
      margin-top: 2rem;
      text-align: center;
      font-size: 0.75rem;
      color: #5f7f9e;
      border-top: 1px solid #dee6ef;
      padding-top: 1.8rem;
    }

    input, select, textarea {
      width: 100%;
      padding: 0.8rem 1rem;
      border: 1px solid #cbd5e1;
      border-radius: 20px;
      font-family: 'Inter', sans-serif;
      font-size: 0.9rem;
    }

    input:focus, textarea:focus, select:focus {
      outline: none;
      border-color: #2c7da0;
      box-shadow: 0 0 0 3px rgba(44,125,160,0.2);
    }

    .input-group {
      margin-bottom: 1.2rem;
    }

    label {
      font-weight: 600;
      font-size: 0.85rem;
      margin-bottom: 0.4rem;
      display: block;
    }
  </style>
</head>
<body>
<div class="container">
  <!-- MAIN PROFILE + CONTACT + PRICING SECTION -->
  <div class="profile-card">
    <div class="name-title">
      <h1>MACHOCHO NDAKWA ASAD</h1>
    </div>
    <div class="badge-contact">
      <div class="contact-item"><i class="fab fa-whatsapp"></i> WhatsApp: <a href="https://wa.me/254719416705" target="_blank">+254 719 416 705</a></div>
      <div class="contact-item"><i class="fas fa-envelope"></i> Email: <a href="mailto:asadndakwa@gmail.com">asadndakwa@gmail.com</a></div>
      <div class="contact-item"><i class="fas fa-phone-alt"></i> Call: +254 719 416 705</div>
      <div class="contact-item"><i class="fas fa-globe-africa"></i> Kenyan</div>
      <div class="contact-item"><i class="fas fa-language"></i> EN · ES · SW</div>
    </div>

    <!-- Consultancy and negotiation contact + pricing tables -->
    <div class="consult-card" style="margin-bottom: 1rem; background: #fafdff; border: 1px solid #dcebf3;">
      <h3><i class="fas fa-handshake"></i> Consultancy & Negotiations</h3>
      <p style="margin-bottom: 0.8rem;">For payment discussions, custom project scoping, and professional consultations, reach out via <strong>WhatsApp</strong> or <strong>Email</strong>. We offer tailored academic & business writing consultancy with rapid feedback.</p>
      <div style="background: #eef3fc; padding: 0.8rem 1rem; border-radius: 28px; margin: 1rem 0;">
        <i class="fas fa-clock"></i> <strong>Timely responses, feedback & results</strong> — We pride ourselves in quality service delivery and client satisfaction.
      </div>
    </div>

    <div class="guarantee">
      <h3><i class="fas fa-shield-alt"></i> Our Core Commitments</h3>
      <div class="guarantee-badge">
        <span><i class="fas fa-robot-slash"></i> 100% AI-FREE Work</span>
        <span><i class="fas fa-file-alt"></i> Plagiarism-Free Guarantee</span>
        <span><i class="fas fa-magic"></i> AI Removal from Existing Assignments</span>
        <span><i class="fas fa-chart-line"></i> Consultancy Services</span>
      </div>
    </div>

    <!-- PRICING SECTION updated as requested -->
    <div style="margin: 1.2rem 0 0.5rem;">
      <h3><i class="fas fa-dollar-sign"></i> International Pricing (per page)</h3>
      <div class="pricing-grid">
        <div class="price-card">
          <h4><i class="fas fa-flag-usa"></i> USA & Canada</h4>
          <div class="price">$4.5 – $10 USD</div>
          <p>Depending on urgency, complexity & magnitude.</p>
        </div>
        <div class="price-card">
          <h4><i class="fas fa-flag-australia"></i> Australia</h4>
          <div class="price">AUD 5 – AUD 9</div>
          <p>Flexible rates for high-quality, AI-free content.</p>
        </div>
        <div class="price-card">
          <h4><i class="fas fa-globe-europe"></i> UK, France & Middle East</h4>
          <div class="price">€3.5 – €5.5 EUR</div>
          <p>Premium consultancy & writing solutions.</p>
        </div>
      </div>
      <p style="font-size: 0.75rem; margin-top: 0.2rem; background: #eef2f7; display: inline-block; padding: 0.2rem 1rem; border-radius: 30px;"><i class="fas fa-comment-dollar"></i> Contact for exact quote — bespoke discounts for bulk orders.</p>
    </div>

    <div class="experience">
      <h3>Professional Experience</h3>
      <div class="exp-item">
        <strong>Freelancer – Academic Writer & Transcriptionist (Self-employed)</strong><br>
        <span>April 2020 – Present</span>
        <ul style="margin-top: 8px; margin-left: 1.3rem; color: #2c3e4e; font-size: 0.85rem;">
          <li>Professional academic writing, transcription, research services (medicine, nursing, psychology, business, humanities).</li>
          <li>International clientele (USA, Canada, UK, Australia, Middle East).</li>
          <li>Confidential, plagiarism-free, AI-scrubbed deliverables.</li>
          <li>Consultancy on complex assignments & research methodologies.</li>
        </ul>
      </div>
      <div class="lang">
        <span><i class="fas fa-trophy"></i> 5+ years expertise</span>
        <span><i class="fas fa-headset"></i> 24/7 client support</span>
        <span><i class="fas fa-rocket"></i> Rapid turnaround</span>
      </div>
    </div>
  </div>

  <!-- TWO COLUMN: form + tickets -->
  <div class="grid-2">
    <!-- Submit issue/assignment form -->
    <div class="form-card">
      <h2><i class="fas fa-pen-ruler"></i> Submit an issue or assignment</h2>
      <div class="sub">Clients: post your tasks. We guarantee AI-free handling & consultancy support.</div>
      <form id="clientTicketForm">
        <div class="input-group">
          <label><i class="far fa-user"></i> Your name / client name</label>
          <input type="text" id="clientName" placeholder="e.g., Dr. Olivia, Mark T." required>
        </div>
        <div class="input-group">
          <label><i class="far fa-envelope"></i> Email (for follow-up & quote)</label>
          <input type="email" id="clientEmail" placeholder="client@example.com" required>
        </div>
        <div class="input-group">
          <label><i class="fas fa-tag"></i> Type</label>
          <select id="ticketType" required>
            <option value="issue">📢 Issue / Concern</option>
            <option value="assignment">📄 Assignment / Task</option>
            <option value="consultation">💼 Consultation Request</option>
          </select>
        </div>
        <div class="input-group">
          <label><i class="fas fa-heading"></i> Short title / subject</label>
          <input type="text" id="ticketTitle" placeholder="e.g., Urgent thesis chapter, AI removal needed" required>
        </div>
        <div class="input-group">
          <label><i class="fas fa-align-left"></i> Detailed description (deadline, page count, instructions)</label>
          <textarea rows="4" id="ticketDesc" placeholder="Describe your issue, assignment, or consultancy need. Mention urgency, word count, subject, and any special requirements. We will respond via email/WhatsApp." required></textarea>
        </div>
        <button type="submit" class="btn"><i class="fab fa-whatsapp"></i> Post request</button>
        <span style="margin-left: 12px; font-size: 0.7rem;">WhatsApp/email follow-up guaranteed</span>
      </form>
      <div id="formFeedback" style="margin-top: 1rem; font-size: 0.8rem;"></div>
    </div>

    <!-- Active tickets board -->
    <div class="tickets-card">
      <h2><i class="fas fa-tasks"></i> Active client requests</h2>
      <div class="sub">Issues, assignments & consultations — handled with writers & consultants</div>
      <div id="ticketsContainer" class="ticket-list">
        <div class="empty-msg"><i class="fas fa-inbox"></i> No requests yet. Use the form to post.</div>
      </div>
      <div style="margin-top: 1rem; text-align: right;">
        <button type="button" id="clearAllBtn" class="btn-outline" style="background: transparent;"><i class="fas fa-trash-alt"></i> Clear all (admin only)</button>
      </div>
      <p style="font-size: 0.7rem; margin-top: 0.8rem; background:#f8fafc; padding: 8px 12px; border-radius: 30px;"><i class="fab fa-whatsapp"></i> <strong>Contact for negotiations:</strong> WhatsApp +254 719 416 705 | Email asadndakwa@gmail.com — pricing from $4.5 per page (US/CA), AUD5-9, €3.5-5.5.</p>
    </div>
  </div>

  <div class="footer-note">
    <i class="far fa-clock"></i> Machocho Ndakwa Asad — AI-Free | Plagiarism-Free | AI Removal | Consultancy. <strong>Timely responses, feedback & results</strong>. Quality service delivery guaranteed.
  </div>
</div>

<script>
  // Load and manage tickets with localStorage
  let tickets = [];

  function loadFromStorage() {
    const stored = localStorage.getItem('asad_consult_tickets');
    if (stored) {
      try {
        tickets = JSON.parse(stored);
      } catch(e) { tickets = []; }
    } else {
      // demo tickets showing new types
      const demoTickets = [
        {
          id: "demo1",
          clientName: "Dr. Rachel (USA)",
          clientEmail: "rachel@example.com",
          type: "assignment",
          title: "Nursing care plan - 6 pages",
          description: "Need APA 7, AI-free, plagiarism report. Urgency: 48 hours. Budget approx $7/page. Please quote.",
          createdAt: new Date(Date.now() - 86400000).toISOString()
        },
        {
          id: "demo2",
          clientName: "Client from UK",
          clientEmail: "uk.client@example.com",
          type: "consultation",
          title: "Consultation for research methodology",
          description: "Need expert advice on qualitative analysis and AI removal of a draft. Discuss pricing.",
          createdAt: new Date(Date.now() - 43200000).toISOString()
        }
      ];
      if (!localStorage.getItem('asad_consult_tickets')) {
        tickets = demoTickets;
        saveToStorage();
      } else {
        tickets = [];
      }
    }
    renderTickets();
  }

  function saveToStorage() {
    localStorage.setItem('asad_consult_tickets', JSON.stringify(tickets));
  }

  function formatDate(iso) {
    if (!iso) return 'Just posted';
    return new Date(iso).toLocaleString(undefined, { month: 'short', day: 'numeric', hour: '2-digit', minute:'2-digit' });
  }

  function escapeHtml(str) {
    if(!str) return '';
    return str.replace(/[&<>]/g, function(m) {
      if(m === '&') return '&amp;';
      if(m === '<') return '&lt;';
      if(m === '>') return '&gt;';
      return m;
    });
  }

  function renderTickets() {
    const container = document.getElementById('ticketsContainer');
    if (!container) return;
    if (tickets.length === 0) {
      container.innerHTML = `<div class="empty-msg"><i class="fas fa-inbox"></i> No requests yet. Use the form to post an issue or assignment.</div>`;
      return;
    }
    const sorted = [...tickets].sort((a,b) => new Date(b.createdAt) - new Date(a.createdAt));
    container.innerHTML = '';
    sorted.forEach(ticket => {
      let typeClass = '';
      let typeLabel = '';
      if (ticket.type === 'issue') { typeClass = 'issue'; typeLabel = 'Issue'; }
      else if (ticket.type === 'assignment') { typeClass = 'assignment'; typeLabel = 'Assignment'; }
      else { typeClass = 'assignment'; typeLabel = 'Consultation'; } 
      const icon = ticket.type === 'issue' ? '<i class="fas fa-exclamation-circle"></i>' : (ticket.type === 'assignment' ? '<i class="fas fa-file-signature"></i>' : '<i class="fas fa-chalkboard-user"></i>');
      const div = document.createElement('div');
      div.className = 'ticket-item';
      div.innerHTML = `
        <div class="ticket-header">
          <span class="ticket-title">${icon} ${escapeHtml(ticket.title)}</span>
          <span class="ticket-type ${typeClass}">${typeLabel}</span>
        </div>
        <div class="ticket-desc">
          <strong>Client:</strong> ${escapeHtml(ticket.clientName)} (${escapeHtml(ticket.clientEmail)})<br>
          <strong>Details:</strong> ${escapeHtml(ticket.description)}
        </div>
        <div class="ticket-meta">
          <span><i class="far fa-calendar-alt"></i> ${formatDate(ticket.createdAt)}</span>
          <button class="delete-ticket" data-id="${ticket.id}"><i class="fas fa-check-circle"></i> Mark handled</button>
        </div>
      `;
      container.appendChild(div);
    });
    document.querySelectorAll('.delete-ticket').forEach(btn => {
      btn.addEventListener('click', (e) => {
        const id = btn.getAttribute('data-id');
        if(id) deleteTicket(id);
      });
    });
  }

  function deleteTicket(id) {
    tickets = tickets.filter(t => t.id !== id);
    saveToStorage();
    renderTickets();
    showFeedback('✔️ Request marked as handled. We will connect with the client shortly.', '#2c7da0');
  }

  function showFeedback(msg, color) {
    const fb = document.getElementById('formFeedback');
    if(fb) {
      fb.innerHTML = `<span style="color:${color};">${msg}</span>`;
      setTimeout(() => fb.innerHTML = '', 3500);
    }
  }

  function addTicket(event) {
    event.preventDefault();
    const clientName = document.getElementById('clientName').value.trim();
    const clientEmail = document.getElementById('clientEmail').value.trim();
    const ticketType = document.getElementById('ticketType').value;
    const title = document.getElementById('ticketTitle').value.trim();
    const desc = document.getElementById('ticketDesc').value.trim();

    if (!clientName || !clientEmail || !title || !desc) {
      showFeedback('❌ Please fill all fields (name, email, title, description).', '#b91c1c');
      return;
    }
    if (!clientEmail.includes('@') || !clientEmail.includes('.')) {
      showFeedback('⚠️ Valid email required for contact/negotiations.', '#b91c1c');
      return;
    }

    const newTicket = {
      id: Date.now() + '-' + Math.random().toString(36).substr(2, 6),
      clientName,
      clientEmail,
      type: ticketType,
      title,
      description: desc,
      createdAt: new Date().toISOString()
    };
    tickets.unshift(newTicket);
    saveToStorage();
    renderTickets();
    document.getElementById('clientTicketForm').reset();
    showFeedback('✅ Request posted! We will contact you via WhatsApp/email for pricing & delivery.', '#1f7a5a');
    document.querySelector('.tickets-card').scrollIntoView({ behavior: 'smooth', block: 'start' });
  }

  function clearAllTickets() {
    if (tickets.length === 0) { showFeedback('No active requests.', '#b45309'); return; }
    if (confirm('Admin only: Clear ALL client requests? This cannot be undone.')) {
      tickets = [];
      saveToStorage();
      renderTickets();
      showFeedback('All requests cleared. Board reset.', '#5b6e8c');
    }
  }

  document.addEventListener('DOMContentLoaded', () => {
    loadFromStorage();
    const form = document.getElementById('clientTicketForm');
    if (form) form.addEventListener('submit', addTicket);
    const clearBtn = document.getElementById('clearAllBtn');
    if (clearBtn) clearBtn.addEventListener('click', clearAllTickets);
  });
</script>
</body>
</html>
