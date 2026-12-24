# Niro EU test

For a **Niro EV owner in Europe or the UK** with an iPhone. It signs in to Kia Connect, shows what your car reports, and can test a command — so we can confirm a European version of Niro Direct can both read and control a Niro.

**You type your Kia email and password into the script, on your own phone.** The password is encrypted on your phone (with Kia's own public key) *before it is sent*, and goes **only to Kia**. The script never sends your email, password, PIN or any token anywhere else, and never shows them in its result.

**Reading is free and changes nothing.** After the status, you can *optionally* test a command (lock, unlock, climate, charge). A command **does** change your car and needs your **Kia PIN** (the one you set for remote controls). By default the script sends no commands. Newer Kia cars use Kia's CCS2 service and older ones (such as a first-generation e-Niro) use the older service; the test reads either, but commands are offered only on a CCS2 car for now. Climate start is offered only if Kia lists the car as **fully electric** (an exact `EV` type), so it can't start on a plug-in or regular hybrid, where remote climate could run the gas engine.

Your email, password and PIN can be saved in this phone's Keychain so you don't retype them. Nothing is saved anywhere else, and nothing leaves the phone except the encrypted password and the PIN to Kia.

The results show the car's battery, charging, range, doors and so on, plus how old the reading is and the result of any command you tested. Long values and your car's VIN are hidden. Read it over before you share it.

This is unofficial and not connected with Kia. The sign-in and commands (device stamp, RSA password, token/control-token exchange, CCS2 calls) are reused from [egmp-bluelink](https://github.com/andyfase/egmp-bluelink-scriptable) (MIT); see [CREDITS](../CREDITS.md).

## How to run it
1. Install the free **Scriptable** app from the App Store.
2. Copy the code below (tap the copy button in its corner).
3. Open Scriptable, tap **+**, paste the code, and tap the play button.
4. Tap **Start**, type your Kia email and password, and let it read the car.
5. To test a command, tap **Test a command**, pick one, and enter your Kia PIN. Otherwise tap **No, finish**.
6. Tap **Copy** and send the results back, with your country and the year of your Niro.

You can delete the script afterward. Reading changes nothing; only a command you choose does.

```js
(async()=>{
// Niro EU test. For a Niro EV owner in Europe or the UK.
// You type your Kia email and password INTO THIS SCRIPT, on your own phone.
// The password is encrypted on your phone (RSA, with Kia's own public key) before it leaves,
// and is sent ONLY to Kia's sign-in server. This script never sends your email, password,
// PIN or any token anywhere else, and never shows them in its result.
// It READS your car's status for free. It can also TEST a command (lock, unlock, climate,
// charge) ONLY if you choose one from the menu and enter your Kia PIN; by default it sends nothing.
// Climate start is allowed only on a car that reports an EV battery, so it can't start on a non-EV.
// Email, password and PIN can be saved in this phone's Keychain so you don't retype them. Nothing
// is saved anywhere else, and nothing leaves the phone except the encrypted password and the PIN to Kia.
// The sign-in and commands (device stamp, RSA password, token/control-token exchange, CCS2 calls)
// are reused from egmp-bluelink by Andy Fase (MIT): https://github.com/andyfase/egmp-bluelink-scriptable
const DOM = "https://prd.eu-ccapi.kia.com:8080", AUTH = "idpconnect-eu.kia.com", CCI = "https://cci-api-eu.kia.com";
const APP_ID = "a2b8469b-30a3-4361-8e13-6fceea8fbe74", SVC_ID = "fdc85c00-0a2f-4c64-bcb4-2cfb1500730a";
const CCI_ID = "01b36c86-79e8-486c-8009-15f2ad88d670", REDIRECT = "https://oneapp.kia.com/redirect";
const CFB = "wLTVxwidmH8CfJYBWSnHD6E0huk0ozdiuygB4hLkM5XCgzAL1Dk5sE36d/bx5PFMbZs=";
const COUNTRY = "de"; // egmp uses "de" EU-wide and the tester confirmed it works; no personal data.
const CLIMATE_TEMP = 21; // °C, used only if you choose "Climate on".
const UA_WEB = "Mozilla/5.0 (Linux; Android 4.1.1; Galaxy Nexus Build/JRO03C) AppleWebKit/535.19 (KHTML, like Gecko) Chrome/18.0.1025.166 Mobile Safari/535.19_CCS_APP_AOS";
const KC_USER = "niro-eu-user", KC_PASS = "niro-eu-pass", KC_PIN = "niro-eu-pin";
const wait = (s) => new Promise((r) => Timer.schedule(s * 1000, false, r));
const within = (p, s) => Promise.race([p, wait(s).then(() => { throw new Error("no answer in " + s + "s"); })]);
const qp = (u, k) => { const m = new RegExp("[?&]" + k + "=([^&]*)").exec(String(u)); return m ? decodeURIComponent(m[1]) : null; };
const ranHex = (n) => Array.from({ length: n }, () => Math.floor(16 * Math.random()).toString(16)).join("");
const tz = (() => { const o = new Date().getTimezoneOffset(), t = Math.abs(o); return (o < 0 ? "+" : "-") + ("0" + Math.floor(t / 60)).slice(-1); })();

// --- device stamp: appId:unixSeconds XOR the app key, base64. Reused from egmp-bluelink (MIT). ---
function stamp() {
  const s = APP_ID + ":" + Math.floor(Date.now() / 1000);
  const a = Data.fromString(s).getBytes(), n = Data.fromBase64String(CFB).getBytes(), L = Math.min(a.length, n.length), r = [];
  for (let i = 0; i < L; i++) r.push((a[i] ^ n[i]) & 255);
  return Data.fromBytes(r).toBase64String();
}

// --- RSA PKCS#1 v1.5 password encryption, pure JS. Reused from egmp-bluelink (MIT). ---
const B64 = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
const B64MAP = (() => { const m = new Map(); for (let i = 0; i < B64.length; i++) m.set(B64[i], i); return m; })();
function b64urlBytes(e) {
  const t = String(e).replace(/-/g, "+").replace(/_/g, "/");
  const i = t.padEnd(t.length + ((4 - t.length % 4) % 4), "=");
  const n = []; let s = 0, r = 0;
  for (const ch of i) { if (ch === "=") break; const v = B64MAP.get(ch); if (typeof v !== "number") throw new Error("bad base64 char"); s = (s << 6) | v; r += 6; if (r >= 8) { r -= 8; n.push((s >> r) & 255); } }
  return n;
}
const toHex = (e) => Array.from(e).map((b) => (b & 255).toString(16).padStart(2, "0")).join("");
const toBig = (e) => e.length === 0 ? 0n : BigInt("0x" + toHex(e));
const nzByte = () => { let e = 0; while (e === 0) e = Math.floor(255 * Math.random()) + 1; return e; };
function utf8(e) { const t = []; for (const ch of e) { const c = ch.codePointAt(0); if (c <= 127) t.push(c); else if (c <= 2047) { t.push(192 | (c >> 6), 128 | (c & 63)); } else if (c <= 65535) { t.push(224 | (c >> 12), 128 | ((c >> 6) & 63), 128 | (c & 63)); } else { t.push(240 | (c >> 18), 128 | ((c >> 12) & 63), 128 | ((c >> 6) & 63), 128 | (c & 63)); } } return t; }
function modPow(base, exp, mod) { if (mod <= 0n) throw new Error("bad modulus"); let a = 1n, n = base % mod, s = exp; while (s > 0n) { if (s & 1n) a = (a * n) % mod; s >>= 1n; n = (n * n) % mod; } return a; }
function i2osp(x, len) { const o = new Array(len).fill(0); let a = x; for (let i = len - 1; i >= 0; i--) { o[i] = Number(a & 0xffn); a >>= 8n; } if (a !== 0n) throw new Error("integer too large"); return o; }
function rsaEncrypt(password, cert) {
  if (!cert || !cert.n || !cert.e) throw new Error("certificate missing modulus or exponent");
  const n = toBig(b64urlBytes(cert.n)), e = toBig(b64urlBytes(cert.e));
  const k = Math.ceil((n === 0n ? 0 : n.toString(2).length) / 8);
  const msg = utf8(password);
  if (msg.length > k - 11) throw new Error("password too long for RSA");
  const psLen = k - msg.length - 3, em = new Array(k);
  em[0] = 0; em[1] = 2; for (let i = 0; i < psLen; i++) em[2 + i] = nzByte(); em[2 + psLen] = 0;
  for (let i = 0; i < msg.length; i++) em[3 + psLen + i] = msg[i];
  const c = modPow(toBig(em), e, n);
  return { hex: toHex(i2osp(c, k)), kid: cert.kid };
}

// --- headers ---
const cciHeaders = (device, extra) => Object.assign({ "client-id": "com.kia.oneapp.eu", "client-name": "kia", "client-version": "1.3.3", "client-os-code": "ios", "client-os-version": "27", "client-device-id": device, "client-device-model": "iPhone", "client-notification-provider-type": "IOS_APPSTORE", locale: "EN", timezone: "Europe/London", Accept: "application/json", "Accept-Language": "en", "User-Agent": "okhttp/3.14.9" }, extra || {});
const spaHeaders = (device, token, extra) => Object.assign({ "User-Agent": "okhttp/3.14.9", offset: tz, "ccsp-service-id": SVC_ID, "ccsp-application-id": APP_ID, "ccsp-device-id": device, Stamp: stamp(), Authorization: token, "Content-Type": "application/json" }, extra || {});
const cookieHeader = (resp) => { if (!resp || !resp.cookies) return ""; return resp.cookies.map((c) => c.name + "=" + c.value).join("; "); };
const mergeCookies = (a, b) => { const m = new Map(); for (const s of [a, b]) if (s) for (const part of s.split(";")) { const t = part.trim(); const i = t.indexOf("="); if (i > 0) m.set(t.slice(0, i).trim(), t.slice(i + 1).trim()); } return Array.from(m.entries()).map(([k, v]) => k + "=" + v).join("; "); };
const header = (hdrs, name) => { if (!hdrs) return null; if (Object.prototype.hasOwnProperty.call(hdrs, name)) return hdrs[name]; const l = name.toLowerCase(); for (const k of Object.keys(hdrs)) if (k.toLowerCase() === l) return hdrs[k]; return null; };

async function req(url, opt) {
  opt = opt || {};
  const r = new Request(url); r.timeoutInterval = opt.timeout || 30; r.method = opt.method || (opt.body !== undefined ? "POST" : "GET"); r.headers = opt.headers || {};
  if (opt.body !== undefined) r.body = opt.body;
  if (opt.noRedirect) r.onRedirect = () => null;
  const text = await r.loadString(); let j = null; try { j = JSON.parse(text); } catch (e) {}
  return { code: r.response ? r.response.statusCode : 0, headers: r.response ? r.response.headers : {}, cookies: cookieHeader(r.response), j, text };
}

const out = ["Niro EU test, iOS " + Device.systemVersion()];
const errOf = (o) => (o && o.j && (o.j.error_description || o.j.error || o.j.errorMessage || (o.j.resMsg && o.j.resMsg.errorMessage) || o.j.message)) || (o ? "HTTP " + o.code : "?");
const say = async (t, m, yes, no) => { const a = new Alert(); a.title = t; a.message = m; a.addAction(yes || "OK"); if (no) a.addCancelAction(no); return (await a.presentAlert()) === 0; };

async function creds() {
  const kc = Keychain;
  let user = kc.contains(KC_USER) ? kc.get(KC_USER) : "";
  let pass = kc.contains(KC_PASS) ? kc.get(KC_PASS) : "";
  const a = new Alert();
  a.title = "Kia sign-in";
  a.message = "Type your Kia Connect email and password. They stay on this phone; the password is encrypted before it's sent, and goes only to Kia.";
  a.addTextField("Email", user); a.addSecureTextField("Password", pass);
  a.addAction(user || pass ? "Use saved / Sign in" : "Sign in"); a.addCancelAction("Cancel");
  if ((await a.presentAlert()) !== 0) return null;
  user = a.textFieldValue(0).trim(); pass = a.textFieldValue(1);
  if (!user || !pass) { await say("Missing", "Email and password are both needed.", "OK"); return null; }
  if (await say("Save on this phone?", "Keep your email and password in this phone's Keychain so you don't retype them? They never leave this phone except the encrypted password to Kia.", "Save", "Don't save")) { kc.set(KC_USER, user); kc.set(KC_PASS, pass); }
  return { user, pass };
}

async function getPin() {
  const kc = Keychain;
  let pin = kc.contains(KC_PIN) ? kc.get(KC_PIN) : "";
  const a = new Alert();
  a.title = "Kia PIN";
  a.message = "Commands need the numeric PIN you set in Kia Connect. It stays on this phone and is sent only to Kia.";
  a.addSecureTextField("PIN", pin);
  a.addAction("OK"); a.addCancelAction("Cancel");
  if ((await a.presentAlert()) !== 0) return null;
  pin = a.textFieldValue(0).trim();
  if (!pin) return null;
  if (!kc.contains(KC_PIN) && await say("Save PIN on this phone?", "Keep the PIN in this phone's Keychain too?", "Save", "Don't save")) kc.set(KC_PIN, pin);
  return pin;
}

// state shared across the run
let device, ccs, car, vehicleId, ccs2, isElectric = false, ccs2Read = false, controlToken = null;

async function fetchControlToken(pin) {
  if (controlToken) return controlToken;
  const t = await within(req(DOM + "/api/v1/user/pin", { method: "PUT", headers: spaHeaders(device, ccs, { vehicleId: vehicleId, ccuCCS2ProtocolSupport: ccs2 }), body: JSON.stringify({ pin: pin, deviceId: device }) }), 35);
  if (t.j && t.j.controlToken) { controlToken = "Bearer " + String(t.j.controlToken).replace(/^Bearer\s+/i, ""); return controlToken; }
  throw new Error("PIN check failed (" + errOf(t) + ")");
}

async function poll(msgId) {
  for (let i = 0; i < 20; i++) {
    const r = await within(req(DOM + "/api/v1/spa/notifications/" + encodeURIComponent(vehicleId) + "/records", { headers: spaHeaders(device, ccs, { ccuCCS2ProtocolSupport: ccs2 }) }), 35);
    const recs = (r.j && r.j.resMsg) || [];
    for (const rec of recs) if (rec.recordId === msgId) { if (rec.result === "success") return true; if (rec.result === "fail" || rec.result === "non-response") return false; }
    await wait(2);
  }
  return null; // timed out
}

async function runCommand(label, path, body, pin) {
  // Hard safety stop: a climate START never goes out unless the car is Kia-listed fully electric.
  if (/temperature/.test(path) && body && body.command === "start" && !isElectric) return label + ": blocked (not a fully electric car)";
  await fetchControlToken(pin);
  const r = await within(req(DOM + "/api/v2/spa/vehicles/" + encodeURIComponent(vehicleId) + path, { method: "POST", headers: spaHeaders(device, controlToken, { ccuCCS2ProtocolSupport: ccs2 }), body: JSON.stringify(body) }), 35);
  const msgId = r.j && r.j.msgId;
  if (!msgId) return label + ": not accepted (" + errOf(r) + ")";
  const ok = await poll(msgId);
  return label + ": " + (ok === true ? "worked" : ok === false ? "rejected by car" : "sent, no confirmation in time");
}

async function actionsMenu() {
  while (true) {
    const a = new Alert();
    a.title = "Test a command? (optional)";
    a.message = "These change your car. Pick one to test it, or Done to finish. Climate start is offered only on an EV.";
    const items = [["Lock", "/ccs2/control/door", { command: "close" }], ["Unlock", "/ccs2/control/door", { command: "open" }]];
    if (isElectric) items.push(["Climate on (" + CLIMATE_TEMP + "\u00B0C)", "/ccs2/control/temperature", { command: "start", windshieldFrontDefogState: false, hvacTempType: 1, heating1: 0, tempUnit: "C", drvSeatLoc: "L", hvacTemp: CLIMATE_TEMP }]);
    items.push(["Climate off", "/ccs2/control/temperature", { command: "stop" }], ["Start charge", "/ccs2/control/charge", { command: "start", ccuCCS2ProtocolSupport: ccs2 }], ["Stop charge", "/ccs2/control/charge", { command: "stop", ccuCCS2ProtocolSupport: ccs2 }]);
    for (const it of items) a.addAction(it[0]);
    a.addCancelAction("Done");
    const pick = await a.presentAlert();
    if (pick < 0) return;
    const [label, path, body] = items[pick];
    const pin = await getPin();
    if (!pin) { out.push("Command " + label + ": skipped (no PIN)"); continue; }
    try { out.push("- " + await runCommand(label, path, body, pin)); }
    catch (e) { out.push("- " + label + ": failed, " + String(e && e.message || e)); }
    if (!(await say("Again?", "Test another command?", "Yes", "Done, show results"))) return;
  }
}

async function main() {
  if (!(await say("Niro EU test", "This reads your car's status (free) and can also test a command if you choose one. You'll type your Kia email and password next; the password is encrypted on this phone and sent only to Kia.", "Start", "Cancel"))) return;
  const cr = await creds(); if (!cr) { out.push("Cancelled before sign-in."); return; }

  // 1. Register a device (with the stamp).
  try {
    const d = await within(req(DOM + "/api/v1/spa/notifications/register", { method: "POST", headers: { "User-Agent": "okhttp/3.14.9", offset: tz, "ccsp-service-id": SVC_ID, "ccsp-application-id": APP_ID, Stamp: stamp(), "Content-Type": "application/json" }, body: JSON.stringify({ pushRegId: ranHex(22) + ":" + ranHex(63) + "-" + ranHex(55), pushType: "APNS", uuid: UUID.string().toLowerCase() }) }), 35);
    device = d.j && d.j.resMsg && d.j.resMsg.deviceId;
    out.push("1. Device registered: " + (device ? "yes" : "no (" + errOf(d) + ")"));
    if (!device) { out.push("Stopped: Kia refused the device registration."); return; }
  } catch (e) { out.push("1. Device registered: failed, " + String(e && e.message || e)); return; }

  // 2. Sign in with the RSA-encrypted password, get an auth code. No browser.
  let code = null;
  try {
    const authUrl = "https://" + AUTH + "/auth/api/v2/user/oauth2/authorize?response_type=code&client_id=" + CCI_ID + "&redirect_uri=" + encodeURIComponent(REDIRECT) + "&lang=en&state=ccsp&country=" + COUNTRY;
    const a1 = await within(req(authUrl, { headers: { "User-Agent": UA_WEB, Accept: "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9", "Accept-Language": "en-GB,en;q=0.9" } }), 35);
    const a2 = await within(req("https://" + AUTH + "/auth/api/v1/accounts/certs", { headers: { "User-Agent": UA_WEB, Accept: "application/json, text/plain, */*", "Accept-Language": "en-GB,en;q=0.9", Cookie: a1.cookies } }), 35);
    const cert = a2.j && (a2.j.retValue && a2.j.retValue.n ? a2.j.retValue : (a2.j.n ? a2.j : null));
    if (!cert || !cert.n || !cert.e) { out.push("2. Signed in and got a code: no (no RSA key: " + errOf(a2) + ")"); out.push("Stopped before sign-in."); return; }
    const enc = rsaEncrypt(cr.pass, cert);
    const form = ["client_id=" + encodeURIComponent(CCI_ID), "encryptedPassword=true", "password=" + encodeURIComponent(enc.hex), "redirect_uri=" + encodeURIComponent(REDIRECT), "scope=", "nonce=", "state=ccsp", "username=" + encodeURIComponent(cr.user), "connector_session_key=", "kid=" + encodeURIComponent(enc.kid || cert.kid || ""), "_csrf="].join("&");
    const a3 = await within(req("https://" + AUTH + "/auth/account/signin", { method: "POST", noRedirect: true, headers: { "User-Agent": UA_WEB, Accept: "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9", "Accept-Language": "en-GB,en;q=0.9", "Content-Type": "application/x-www-form-urlencoded", Cookie: mergeCookies(a1.cookies, a2.cookies) }, body: form }), 35);
    const loc = header(a3.headers, "location");
    code = loc ? qp(loc, "code") : null;
    // Kia may return the code inside a 200 HTML page (a JS/meta redirect) rather than a 302.
    if (!code && a3.text) {
      const bm = /https?:\/\/[^"'<>\s]*[?&]code=([A-Za-z0-9._%-]{8,})/i.exec(a3.text) || /[?&]code=([A-Za-z0-9._%-]{12,})/.exec(a3.text);
      if (bm) code = decodeURIComponent(bm[1]);
    }
    if (!code) {
      // Diagnostics (no secrets): show where Kia redirected and any error, so we can tell a wrong
      // password apart from a server block apart from a format problem.
      const where = (u) => { try { const m = /^https?:\/\/([^\/?#]+)([^?#]*)(\?.*)?$/.exec(String(u)); const host = m ? m[1] : "?"; const path = m && m[2] ? m[2] : ""; const keys = m && m[3] ? m[3].slice(1).split("&").map((kv) => kv.split("=")[0]).join(",") : ""; return host + path + (keys ? " ?" + keys : ""); } catch (e) { return "?"; } };
      const er = loc ? qp(loc, "error") : null, ed = loc ? qp(loc, "error_description") : null;
      out.push("2. Signed in and got a code: no");
      out.push("   sign-in HTTP " + a3.code + "; cookies: authorize=" + ((a1.cookies || "").split(";").filter(Boolean).length) + ", certs=" + ((a2.cookies || "").split(";").filter(Boolean).length) + "; RSA key kid " + (cert.kid ? "yes" : "no"));
      if (loc) out.push("   redirect \u2192 " + where(loc)); else out.push("   (no redirect header; body " + (a3.text ? a3.text.length + " chars" : "empty") + ")");
      if (er || ed) out.push("   error: " + [er, ed].filter(Boolean).join(" \u2014 "));
      // If Kia returned a page instead of a redirect, work out what page it is (no personal data).
      if (!loc && a3.text) {
        const body = a3.text;
        const tm = /<title[^>]*>([^<]*)<\/title>/i.exec(body);
        if (tm && tm[1].trim()) out.push("   page title: " + tm[1].trim().slice(0, 80));
        const sig = [];
        for (const [lbl, rx] of [["has-code", /code=|\/redirect\b/i], ["error-word", /invalid|incorrect|not ?match|wrong|fail(ed|ure)?|locked|denied/i], ["password-word", /password|passwort|mot de passe|contrase/i], ["consent/terms", /consent|agree|terms|privacy|einwillig|datenschutz/i], ["login-form", /type=["']?password|name=["']?(username|email|user_id)/i], ["json", /^\s*[\[{]/], ["spa-shell", /<app-root|ng-version|id=["']root["']|main\.[0-9a-f]+\.js|runtime\.[0-9a-f]+\.js|polyfills/i]]) if (rx.test(body)) sig.push(lbl);
        // Report the exact "bot"-ish word that matched, since a harmless <meta name="robots"> trips it.
        const botM = /captcha|recaptcha|hcaptcha|robots?|unusual|abnormal|suspicious|blocked/i.exec(body);
        if (botM) sig.push('bot-word="' + botM[0] + '"');
        out.push("   page kind: " + (sig.join(", ") || "unrecognised"));
        out.push("   scripts=" + (body.match(/<script/gi) || []).length + ", metaRobots=" + (/name=["']robots["']/i.test(body) ? "yes" : "no"));
        const plain = body.replace(/<script[\s\S]*?<\/script>/gi, " ").replace(/<[^>]+>/g, " ").replace(/\s+/g, " ").trim();
        if (plain) out.push("   visible text: " + plain.slice(0, 160));
        else out.push("   visible text: (none \u2014 page is script/markup only)");
      }
      if (loc && /authorization|consent|web\/v1\/user/i.test(loc)) { out.push("Stopped: this looks like a one-time consent. Open the Kia app once, accept the terms, then try again."); return; }
      out.push("Stopped at sign-in. If the error says the password is wrong, re-check it; otherwise Kia may be blocking the automated sign-in.");
      return;
    }
  } catch (e) { out.push("2. Signed in and got a code: failed, " + String(e && e.message || e)); return; }

  // 3. Code -> first token.
  let tok;
  try {
    const t = await within(req(CCI + "/domain/api/v1/auth/token?code=" + encodeURIComponent(code), { method: "POST", headers: cciHeaders(device) }), 35);
    tok = t.j;
    out.push("3. First token: " + (tok && tok.accessToken ? "yes" : "no (" + errOf(t) + ")"));
    if (!(tok && tok.accessToken)) { out.push("Stopped at the first token."); return; }
  } catch (e) { out.push("3. First token: failed, " + String(e && e.message || e)); return; }

  // 4. First token -> car token.
  try {
    const h = cciHeaders(device, { Authentication: tok.nonCcsToken || "", authorization: "Bearer " + String(tok.accessToken).replace(/^Bearer\s+/i, "") });
    if (tok.exchangeableAccessToken) { h["exchangeable-token"] = tok.exchangeableAccessToken; h["non-ccs-token"] = tok.nonCcsToken || ""; }
    const x = await within(req(CCI + "/domain/api/v1/auth/token-exchange?serviceType=CCS", { method: "POST", headers: h }), 35);
    const a = x.j && (x.j.accessToken || x.j.ccsAccessToken);
    ccs = a ? "Bearer " + String(a).replace(/^Bearer\s+/i, "") : null;
    out.push("4. Car token: " + (ccs ? "yes" : "no (" + errOf(x) + ")"));
    if (!ccs) { out.push("Stopped at the car token."); return; }
  } catch (e) { out.push("4. Car token: failed, " + String(e && e.message || e)); return; }

  // 5. Car list.
  try {
    const v = await within(req(DOM + "/api/v1/spa/vehicles", { headers: spaHeaders(device, ccs) }), 35);
    const cars = (v.j && v.j.resMsg && v.j.resMsg.vehicles) || [];
    out.push("5. Cars found: " + cars.length + (cars.length ? " (" + cars.map((c) => (c.type || c.vehicleName || "?")).join(", ") + ")" : " (" + errOf(v) + ")"));
    if (!cars.length) { out.push("Stopped: the key reached Kia but found no car."); return; }
    car = cars[0];
    vehicleId = car.vehicleId || car.vehicleKey || car.id;
    ccs2 = String(car.ccuCCS2ProtocolSupport || 0);
    out.push("   type=" + (car.type || "?") + ", ccuCCS2ProtocolSupport=" + (car.ccuCCS2ProtocolSupport === undefined ? "?" : car.ccuCCS2ProtocolSupport) + (car.protocolType !== undefined ? ", protocolType=" + car.protocolType : ""));
  } catch (e) { out.push("5. Cars found: failed, " + String(e && e.message || e)); return; }

  // Climate start can run the engine on a hybrid, so allow it ONLY on a car Kia lists as
  // fully electric: an exact "EV" type in the vehicle list. PHEV/HEV/unknown/missing = not electric.
  isElectric = String(car.type || "").trim().toUpperCase() === "EV";
  out.push("Fully electric (Kia type): " + (isElectric ? "yes" : "no") + " (type=" + (car.type || "?") + ")");

  // 6. Car status. The newer cars use the CCS2 endpoint; an older Niro (first-gen e-Niro) uses the
  // v1 one. Try CCS2 first, then fall back to v1 so either car still gives a reading. Shape varies;
  // we just surface battery/charge/range/door fields. Long values and the VIN are hidden.
  const walk = (o, p, acc) => { if (o && typeof o === "object" && acc.length < 60) Object.keys(o).forEach((k) => { const v = o[k]; const path = p.concat(k); if (v !== null && typeof v === "object") walk(v, path, acc); else if (/soc|batter|charg|range|dte|distance|odo|door|lock|temp|tire|plug|ratio|remain/i.test(path.join("."))) acc.push(path.slice(-2).join(".") + ": " + v); }); return acc; };
  try {
    const s = await within(req(DOM + "/api/v1/spa/vehicles/" + encodeURIComponent(vehicleId) + "/ccs2/carstatus/latest", { timeout: 40, headers: spaHeaders(device, ccs, { ccuCCS2ProtocolSupport: ccs2 }) }), 40);
    if (s.j && s.j.resMsg) {
      ccs2Read = true;
      out.push("6. Status: yes (CCS2)");
      out.push(...walk(s.j.resMsg, [], []).slice(0, 40));
    } else {
      // Fall back to the older (non-CCS2) read.
      const o = await within(req(DOM + "/api/v1/spa/vehicles/" + encodeURIComponent(vehicleId) + "/status/latest", { timeout: 40, headers: spaHeaders(device, ccs, { ccuCCS2ProtocolSupport: ccs2 }) }), 40);
      if (o.j && o.j.resMsg) {
        out.push("6. Status: yes (older service, not CCS2) — CCS2 said: " + errOf(s));
        out.push(...walk(o.j.resMsg, [], []).slice(0, 40));
      } else {
        out.push("6. Status: no (CCS2: " + errOf(s) + "; older: " + errOf(o) + ")");
      }
    }
  } catch (e) { out.push("6. Status: failed, " + String(e && e.message || e)); }

  // 7. Optional: test commands. Only offered when the CCS2 read worked, because the commands in
  // this test use the CCS2 control endpoints. A car on the older service reads fine but its
  // commands need a different path that isn't built yet.
  if (ccs && vehicleId) {
    if (!ccs2Read) { out.push("Commands: not offered — your car uses Kia's older service, which needs a different command path (not built yet)."); return; }
    if (await say("Reading done", "Reading worked. Want to test a command (lock, unlock, climate, charge)? This will actually change your car and needs your Kia PIN.", "Test a command", "No, finish")) await actionsMenu();
  }
}

await main();
// Hide anything secret-looking from the result the tester copies.
const hide = (t) => [CFB].reduce((x, v) => x.split(v).join("key"), t).replace(/[^\s@<>"']+@[^\s@<>"']+\.[^\s@<>"']+/g, "email").replace(/[A-Za-z0-9+/=_-]{28,}/g, "hidden");
const text = hide(out.join("\n"));
if (await say("Results", text + "\n\nRead it over, then send it back with your country and the year of your Niro.", "Copy", "Close")) Pasteboard.copy(text);
Script.complete();
})()
```

If pasting doesn't work, download `Niro EU status test.scriptable` from this folder and open it in Scriptable.
