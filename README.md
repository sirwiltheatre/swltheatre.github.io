# swltheatre.github.io
<!DOCTYPE html> <html lang="en" class="scroll-smooth"> <head> <meta charset="UTF-8" /> <metaname="viewport" content="width=device-width, initial-scale=1.0" /> <title>SWL Theatre Productions | Sir Wilfrid Laurier Secondary School</title> <link rel="preconnect"href="https://googleapis.com"> <link rel="preconnect" href="https://gstatic.com" crossorigin> <link href="https://googleapis.com" rel="stylesheet"> <style> :root { /* SWL Theatre Palette: Dark Violet, Deep Burgundy, Light Pale Gold */ --bg-violet: #0c0814; --bg-card: #150f22; --bg-card-hover: #1d152e; --burgundy: #6e1423; --burgundy-bright: #941b2f; --burgundy-glow: rgba(110, 20, 35, 0.45); --violet-glow: rgba(98, 54, 168, 0.25); --pale-gold: #f3e39c; --pale-gold-dim: rgba(243, 227, 156, 0.14); --text-main: #f8f6fc; --text-muted: #b5adc4; --border: rgba(243, 227, 156, 0.14); } * { box-sizing: border-box; margin: 0; padding: 0; } body { background-color: var(--bg-violet); color: var(--text-main); font-family: 'Plus Jakarta Sans', sans-serif; line-height: 1.6; overflow-x: hidden; } h1, h2, h3, .serif { font-family: 'Playfair Display', serif; } /* Mouse-following Stage Spotlight */ .spotlight { position: fixed; inset: 0; pointer-events: none; z-index: 1; background: radial-gradient(680px circle at var(--x, 50%) var(--y, 20%), rgba(243, 227, 156, 0.08), rgba(110, 20, 35, 0.07) 40%, transparent 75% ); } /* Sticky Glass Header */ header { position: sticky; top: 0; z-index: 50; background: rgba(12, 8, 20, 0.86); backdrop-filter: blur(14px); border-bottom: 1px solid var(--border); } .nav-container { max-width: 1220px; margin: 0 auto; padding: 0.95rem 1.5rem; display: flex; align-items: center; justify-content: space-between; } .brand { display: flex; align-items: center; gap: 0.8rem; text-decoration: none; color: var(--text-main); } .brand-badge { width: 42px; height: 42px; border-radius: 12px; background: linear-gradient(135deg, var(--burgundy), #2d1247); border: 1px solid var(--pale-gold); display: grid; place-items: center; font-family: 'Playfair Display', serif; font-weight: 700; color: var(--pale-gold); font-size: 0.95rem; letter-spacing: 0.04em; } .brand-text span { display: block; font-weight: 700; letter-spacing: 0.03em; font-size: 0.95rem; } .brand-text small { display: block; color: var(--pale-gold); font-size: 0.68rem; letter-spacing: 0.14em; text-transform: uppercase; } nav ul { display: flex; list-style: none; gap: 1.5rem; align-items: center; } nav a { color: var(--text-muted); text-decoration: none; font-size: 0.88rem; font-weight: 500; transition: color 0.25s ease; } nav a:hover { color: var(--pale-gold); } .btn { display: inline-flex; align-items: center; justify-content: center; gap: 0.5rem; padding: 0.72rem 1.35rem; border-radius: 999px; font-weight: 600; font-size: 0.88rem; text-decoration: none; cursor: pointer; border: none; transition: transform 0.25s ease, box-shadow 0.25s ease, background 0.25s ease; } .btn-gold { background: var(--pale-gold); color: #160e24; } .btn-gold:hover { transform: translateY(-2px); box-shadow: 0 10px 25px rgba(243, 227, 156, 0.28); } .btn-burgundy { background: var(--burgundy); color: var(--text-main); border: 1px solid rgba(243, 227, 156, 0.25); } .btn-burgundy:hover { background: var(--burgundy-bright); transform: translateY(-2px); } .btn-outline { background: transparent; color: var(--text-main); border: 1px solid var(--border); } .btn-outline:hover { border-color: var(--pale-gold); color: var(--pale-gold); transform: translateY(-2px); } .menu-toggle { display: none; background: none; border: 1px solid var(--border); color: var(--text-main); padding: 0.45rem 0.75rem; border-radius: 8px; font-size: 1.1rem; cursor: pointer; } /* Hero Section with Velvet Curtains & Violet Glow */ .hero { position: relative; padding: 6rem 1.5rem 5rem; background: radial-gradient(circle at 20% 10%, var(--violet-glow), transparent 55%), radial-gradient(circle at 80% 0%, var(--burgundy-glow), transparent 60%), repeating-linear-gradient(90deg, rgba(110, 20, 35, 0.11) 0px, rgba(110, 20, 35, 0.11) 30px, rgba(12, 8, 20, 0.5) 30px, rgba(12, 8, 20, 0.5) 60px ); border-bottom: 1px solid var(--border); } .hero-grid { max-width: 1220px; margin: 0 auto; display: grid; grid-template-columns: 1.25fr 0.75fr; gap: 3.5rem; align-items: center; position: relative; z-index: 2; } .eyebrow { display: inline-block; color: var(--pale-gold); font-size: 0.78rem; font-weight: 700; letter-spacing: 0.2em; text-transform: uppercase; margin-bottom: 0.9rem; } .hero h1 { font-size: clamp(2.6rem, 5.2vw, 4.4rem); line-height: 1.08; margin-bottom: 1.2rem; } .hero h1 em { color: var(--pale-gold); font-style: italic; } .hero p { color: var(--text-muted); font-size: 1.08rem; max-width: 580px; margin-bottom: 2rem; } .hero-actions { display: flex; flex-wrap: wrap; gap: 0.9rem; } /* 3D Tilt Playbill */ .playbill-wrapper { perspective: 1000px; display: flex; justify-content: center; } .playbill { width: 100%; max-width: 350px; background: linear-gradient(165deg, #1d1330, #0e0917); border: 1px solid rgba(243, 227, 156, 0.4); border-radius: 18px; padding: 1.5rem; box-shadow: 0 28px 55px rgba(0, 0, 0, 0.7); transition: transform 0.18s ease; } .playbill-header { background: var(--pale-gold); color: #160e24; text-align: center; font-weight: 800; letter-spacing: 0.2em; font-size: 0.82rem; padding: 0.45rem; border-radius: 6px; margin-bottom: 1.2rem; } .playbill-stage { height: 225px; border-radius: 12px; background: radial-gradient(circle at 50% 25%, #8a1c2e, #241038 85%); display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 1.25rem; border: 1px solid rgba(243, 227, 156, 0.18); margin-bottom: 1.2rem; } .playbill-stage .icon { font-size: 2.75rem; margin-bottom: 0.4rem; } .playbill-meta { display: flex; justify-content: space-between; font-size: 0.76rem; color: var(--pale-gold); border-top: 1px solid var(--border); padding-top: 0.85rem; letter-spacing: 0.05em; } /* Infinite Marquee */ .marquee { background: linear-gradient(90deg, var(--burgundy), #471337, var(--burgundy)); color: var(--pale-gold); padding: 0.85rem 0; overflow: hidden; white-space: nowrap; border-bottom: 1px solid var(--border); position: relative; z-index: 2; } .marquee-track { display: inline-block; animation: scrollMarquee 28s linear infinite; font-weight: 700; font-size: 0.82rem; letter-spacing: 0.18em; text-transform: uppercase; } .marquee-track span { margin: 0 1.25rem; } @keyframes scrollMarquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } } /* Sections */ section { max-width: 1220px; margin: 0auto; padding: 5.25rem 1.5rem; position: relative; z-index: 2; } .section-header { margin-bottom: 2.75rem; display: flex; justify-content: space-between; align-items: flex-end; flex-wrap: wrap; gap: 1rem; } .section-header h2 { font-size: clamp(2rem, 3.8vw, 2.9rem); margin-top: 0.3rem; } /* Current Production & Box Office */ .featured-grid { display: grid; grid-template-columns: 1.45fr 1fr; gap: 2rem; } .card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 20px; padding: 2.35rem; transition: transform 0.3s ease, border-color 0.3s ease, background 0.3s ease; } .card:hover { border-color: rgba(243, 227, 156, 0.42); background: var(--bg-card-hover); } .pill { display: inline-block; background: var(--pale-gold-dim); color: var(--pale-gold); padding: 0.35rem 0.9rem; border-radius: 999px; font-size: 0.78rem; font-weight: 700; letter-spacing: 0.08em; margin-bottom: 1rem; } .card h3{ font-size: 2.1rem; margin-bottom: 0.85rem; } .card p { color: var(--text-muted); margin-bottom: 1.65rem; } .showtimes-list { list-style: none; margin: 1rem 0 1.65rem; } .showtimes-list li { display: flex; justify-content: space-between; padding: 0.75rem 0; border-bottom: 1px solid var(--border); font-size: 0.94rem; } .showtimes-list li span:last-child { color: var(--pale-gold);
font-weight: 600;
}
/* Department Spotlights */
.dept-grid {
display: grid;
grid-template-columns: repeat(4, 1fr);
gap: 1.5rem;
}
.dept-card {
background: var(--bg-card);
border: 1px solid var(--border);
border-radius: 18px;
padding: 1.75rem;
transition: transform 0.3s ease, border-color 0.3s ease;
}
.dept-card:hover {
transform: translateY(-5px);
border-color: var(--pale-gold);
}
.dept-icon {
width: 46px;
height: 46px;
border-radius: 12px;
background: linear-gradient(135deg, var(--burgundy), #2c1445);
display: grid;
place-items: center;
font-size: 1.35rem;
margin-bottom: 1.1rem;
border: 1px solid rgba(243, 227, 156, 0.25);
}
.dept-card h3 {
font-size: 1.3rem;
margin-bottom: 0.5rem;
color: var(--pale-gold);
}
.dept-card p {
font-size: 0.9rem;
color: var(--text-muted);
}
/* Past Productions Archive */
.filter-bar {
display: flex;
gap: 0.6rem;
flex-wrap: wrap;
}
.filter-btn {
background: var(--bg-card);
color: var(--text-muted);
border: 1px solid var(--border);
padding: 0.45rem 1rem;
border-radius: 999px;
font-size: 0.82rem;
font-weight: 600;
cursor: pointer;
transition: all 0.2s ease;
}
.filter-btn.active, .filter-btn:hover {
background: var(--burgundy);
color: var(--pale-gold);
border-color: var(--pale-gold);
}
.past-grid {
display: grid;
grid-template-columns: repeat(2, 1fr);
gap: 1.75rem;
}
.past-card {
background: var(--bg-card);
border: 1px solid var(--border);
border-radius: 18px;
overflow: hidden;
display: grid;
grid-template-columns: 150px 1fr;
transition: transform 0.3s ease, border-color 0.3s ease;
}
.past-card:hover {
transform: translateY(-4px);
border-color: var(--pale-gold);
}
.past-poster {
background: linear-gradient(160deg, var(--burgundy), #231138);
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
padding: 1rem;
text-align: center;
border-right: 1px solid var(--border);
}
.past-poster span {
font-size: 2.2rem;
margin-bottom: 0.5rem;
}
.past-year {
background: rgba(12, 8, 20, 0.85);
border: 1px solid var(--pale-gold);
color: var(--pale-gold);
padding: 0.2rem 0.65rem;
border-radius: 999px;
font-size: 0.72rem;
font-weight: 700;
}
.past-body {
padding: 1.5rem;
}
.past-body h3 {
font-size: 1.35rem;
margin-bottom: 0.45rem;
}
.past-body p {
color: var(--text-muted);
font-size: 0.88rem;
margin-bottom: 1rem;
}
/* Socials & Community Hub */
.socials-banner {
background: linear-gradient(135deg, #1b102e, #360d1b);
border: 1px solid rgba(243, 227, 156, 0.3);
border-radius: 22px;
padding: 3rem;
display: flex;
align-items: center;
justify-content: space-between;
flex-wrap: wrap;
gap: 2rem;
}
.social-links {
display: flex;
flex-wrap: wrap;
gap: 0.85rem;
}
/* Footer */
footer {
border-top: 1px solid var(--border);
background: #07050c;
padding: 4rem 1.5rem 2.5rem;
position: relative;
z-index: 2;
}
.footer-grid {
max-width: 1220px;
margin: 0 auto;
display: grid;
grid-template-columns: 1.5fr 1fr 1fr;
gap: 2.5rem;
padding-bottom: 2.5rem;
border-bottom: 1px solid var(--border);
}
.footer-grid h4 {
color: var(--pale-gold);
font-size: 0.82rem;
letter-spacing: 0.14em;
text-transform: uppercase;
margin-bottom: 1rem;
}
.footer-grid p, .footer-grid a {
color: var(--text-muted);
font-size: 0.9rem;
text-decoration: none;
display: block;
margin-bottom: 0.5rem;
}
.footer-grid a:hover {
color: var(--pale-gold);
}
.copyright {
max-width: 1220px;
margin: 1.5rem auto 0;
display: flex;
justify-content: space-between;
flex-wrap: wrap;
gap: 1rem;
font-size: 0.8rem;
color: var(--text-muted);
}
/* Reveal Animation */
.reveal {
opacity: 0;
transform: translateY(26px);
transition: opacity 0.7s ease, transform 0.7s ease;
}
.reveal.visible {
opacity: 1;
transform: translateY(0);
}
/* Modal */
.modal-backdrop {
position: fixed;
inset: 0;
background: rgba(5, 3, 10, 0.82);
backdrop-filter: blur(6px);
display: none;
place-items: center;
padding: 1.5rem;
z-index: 100;
}
.modal-backdrop.open {
display: grid;
}
.modal-box {
background: var(--bg-card);
border: 1px solid var(--pale-gold);
border-radius: 18px;
max-width: 480px;
width: 100%;
padding: 2rem;
position: relative;
}
.modal-close {
position: absolute;
top: 1rem;
right: 1.25rem;
background: none;
border: none;
color: var(--text-muted);
font-size: 1.5rem;
cursor: pointer;
}
/* Responsive */
@media (max-width: 960px) {
.hero-grid, .featured-grid, .past-grid, .footer-grid {
grid-template-columns: 1fr;
}
.dept-grid {
grid-template-columns: repeat(2, 1fr);
}
}
@media (max-width: 680px) {
.dept-grid, .past-card {
grid-template-columns: 1fr;
}
.past-poster {
border-right: none;
border-bottom: 1px solid var(--border);
padding: 1.5rem;
}
nav ul {
display: none;
flex-direction: column;
position: absolute;
top: 100%;
left: 0;
right: 0;
background: #100b1c;
padding: 1.5rem;
border-bottom: 1px solid var(--border);
}
nav ul.show {
display: flex;
}
.menu-toggle {
display: block;
}
}




SWL

SWL Theatre Productions
Sir Wilfrid Laurier S.S.

☰

	•	This Season
	•	Departments
	•	Past Productions
	•	Socials & Contact
	•	🎟️ Buy Tickets
Sir Wilfrid Laurier Secondary School · Ottawa
Bold stories. Unforgettable stage magic.

Welcome to SWL Theatre Productions. From show-stopping musicals to student-led lighting, sound, and set design, our company brings the Lancer community together under the spotlight.
Get Shrek: The Musical Tickets
Explore Past Shows ↘

SWL PLAYBILL · 2026–27

👑
Shrek: The Musical

Mainstage Musical Production
SIR WILFRID LAURIER
OTTAWA, ON




SWL THEATRE PRODUCTIONS ✦
NOW PRESENTING: SHREK: THE MUSICAL ✦
CAST · TECH CREW · PIT BAND · SET DESIGN ✦
SIR WILFRID LAURIER SECONDARY SCHOOL ✦
SWL THEATRE PRODUCTIONS ✦
NOW PRESENTING: SHREK: THE MUSICAL ✦
CAST · TECH CREW · PIT BAND · SET DESIGN ✦
SIR WILFRID LAURIER SECONDARY SCHOOL ✦


2026–2027 Season Feature
This Year on the SWL Stage

CURRENT PRODUCTION · 2026–27
Shrek: The Musical

Everyone’s favorite ogre takes center stage! Join SWL Theatre Productions for a big, bright, fairy-tale musical comedy packed with powerhouse vocals, hilarious fairytale misfits, custom-built swamp sets, and live accompaniment.
🎟️ Purchase Tickets
📖 Digital Programme

BOX OFFICE & CURTAIN TIMES
Performance Schedule

	•	Opening Night7:00 PM · SWL Auditorium
	•	Evening Performance 27:00 PM · SWL Auditorium
	•	Evening Performance 37:00 PM · SWL Auditorium
	•	Closing Night7:00 PM · SWL Auditorium

Doors open 30 minutes prior to curtain. Update exact dates above once finalized!

Behind & On The Stage
Department Spotlights

🎭
Acting & Vocals

From lead roles to ensemble choreography, our cast brings energy, character work, and live harmonies to every scene.
🎛️
Lighting & Sound

Student technicians run wireless mics, cue-to-cue spotlighting, and live audio mixing from the SWL booth.
🔨
Sets, Props & Stage

Carpenters, scenic painters, and backstage deck crew design, build, and transform entire worlds between scenes.
👗
Costumes & Makeup

Transforming students into fairy-tale creatures, rock legends, and underworld spirits through custom wardrobe and SFX makeup.

The SWL Vault
Past Productions
All Shows
2026
2025
2024

⚡
MARCH 2026


Puffs, or Seven Increasingly Eventful Years at a Certain School of Magic and Magic

A fast-paced, hilarious look at seven years of wizarding school life from the perspective of the loyal, overlooked Puffs.
View Show Gallery

🥀
NOV 2025


Hadestown: Teen Edition

Mythic storytelling meets New Orleans-inspired folk and jazz in this unforgettable journey to the underworld and back.
View Show Gallery

🔥
FEB 2025


Carrie: The Musical

A gripping, dramatic rock musical exploring high school intensity, telekinetic suspense, and theatrical lighting effects.
View Show Gallery

🧜‍♀️
FEB 2024


Disney's The Little Mermaid

Vibrant under-the-sea choreography, colorful costumes, and beloved classic songs brought to life on the SWL stage.
View Show Gallery



Backstage Access
Follow SWL Theatre Productions

Catch rehearsal sneak peeks, cast reveals, countdowns to opening night, and ticket drops on our official social channels.
📸 Instagram
🎵 TikTok
▶️ YouTube

SWL Theatre Productions

Sir Wilfrid Laurier Secondary School

1515 Tenth Line Rd, Orléans / Ottawa, ON

Student Theatre · Arts & Tech Crew
Quick Navigation
Shrek: The Musical (2026–27)
Department Spotlights
Past Productions Archive
Social Media
Box Office & Support
Buy Show Tickets
Become a Sponsor
Auditions & Crew Sign-Up

© 2026 SWL Theatre Productions · Sir Wilfrid Laurier Secondary School.
Dark Violet · Burgundy · Pale Gold Edition

×
SWL Box Office
Title

Details
Close


// 1. Cursor Stage Spotlight
const spotlight = document.getElementById('spotlight');
window.addEventListener('mousemove', (e) => {
spotlight.style.setProperty('--x', ${e.clientX}px);
spotlight.style.setProperty('--y', ${e.clientY}px);
});
// 2. 3D Playbill Tilt
const card = document.getElementById('playbillCard');
card.addEventListener('mousemove', (e) => {
const rect = card.getBoundingClientRect();
const x = (e.clientX - rect.left) / rect.width - 0.5;
const y = (e.clientY - rect.top) / rect.height - 0.5;
card.style.transform = rotateY(${x * 16}deg) rotateX(${-y * 16}deg);
});
card.addEventListener('mouseleave', () => {
card.style.transform = 'rotateY(0deg) rotateX(0deg)';
});
// 3. Scroll Reveal
const observer = new IntersectionObserver((entries) => {
entries.forEach((entry) => {
if (entry.isIntersecting) entry.target.classList.add('visible');
});
}, { threshold: 0.12 });
document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
// 4. Past Productions Year Filter
function filterShows(year, btn) {
document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
btn.classList.add('active');
document.querySelectorAll('.past-card').forEach(card => {
card.style.display = (year === 'all' || card.dataset.year === year) ? 'grid' : 'none';
});
}
// 5. Mobile Navigation
document.getElementById('menuToggle').addEventListener('click', () => {
document.getElementById('navMenu').classList.toggle('show');
});
// 6. Modals
const backdrop = document.getElementById('modalBackdrop');
function openInfoModal(title, body) {
document.getElementById('modalEyebrow').textContent = 'SWL Theatre Productions';
document.getElementById('modalTitle').textContent = title;
document.getElementById('modalBody').textContent = body;
document.getElementById('modalActionArea').innerHTML = <button class="btn btn-gold" onclick="closeModal()">Got It</button>;
backdrop.classList.add('open');
}
function openTicketModal() {
document.getElementById('modalEyebrow').textContent = 'SWL Box Office';
document.getElementById('modalTitle').textContent = 'Tickets: Shrek: The Musical';
document.getElementById('modalBody').textContent = 'Tickets are available through SchoolCash Online and at the SWL Auditorium Box Office 30 minutes before curtain. Replace the button link below with your SchoolCash Online URL!';
document.getElementById('modalActionArea').innerHTML = <a href="https://schoolcashonline.com" target="_blank" class="btn btn-gold">Go to SchoolCash Online ↗</a> <button class="btn btn-outline" onclick="closeModal()">Close</button>;
backdrop.classList.add('open');
}
function closeModal() {
backdrop.classList.remove('open');
}
