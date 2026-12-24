# Niro EU status test

For a **Niro EV owner in Europe or the UK** with an iPhone. It signs you in on Kia's own page and shows what your car reports, to confirm a European version of Niro Direct can read a Niro.

**You sign in on Kia's own page.** This script never sees, asks for or saves your email, password or sign-in code. **It only reads.** It can't lock, unlock or start anything.

The results are the car's battery, charging, range, doors and so on, plus how old the reading is. Long values and your car's VIN are hidden. Read it over before you share it.

This is unofficial and not connected with Kia. The sign-in is reused from [egmp-bluelink](https://github.com/andyfase/egmp-bluelink-scriptable) (MIT); see [CREDITS](../CREDITS.md).

## How to run it
1. Install the free **Scriptable** app from the App Store.
2. Copy the code below (tap the copy button in its corner).
3. Open Scriptable, tap **+**, paste the code, and tap the play button.
4. Tap **Start**, then sign in on Kia's page. When it goes blank or shows an error, tap **Done** at the top right.
5. Tap **Copy** and send the results back, with your country and the year of your Niro.

Not in the UK? Change `const COUNTRY = "gb";` near the top to your country code, such as `de` or `fr`.

You can delete the script afterward. Signing in here changes nothing on your account.

```js
// Niro EU status test. For a Niro EV owner in Europe or the UK.
// You sign in on KIA'S OWN page. This script never sees, asks for or saves your email, password or sign-in code.
// It reads your car's status. It sends NO commands: it can't lock, unlock or start anything.
// The sign-in method is reused from egmp-bluelink by Andy Fase (MIT), https://github.com/andyfase/egmp-bluelink-scriptable
const DOM = "https://prd.eu-ccapi.kia.com:8080", AUTH = "idpconnect-eu.kia.com", CCI = "https://cci-api-eu.kia.com";
const APP_ID = "a2b8469b-30a3-4361-8e13-6fceea8fbe74", SVC_ID = "fdc85c00-0a2f-4c64-bcb4-2cfb1500730a";
const CCI_ID = "01b36c86-79e8-486c-8009-15f2ad88d670", REDIRECT = "https://oneapp.kia.com/redirect";
const CFB = "wLTVxwidmH8CfJYBWSnHD6E0huk0ozdiuygB4hLkM5XCgzAL1Dk5sE36d/bx5PFMbZs=";
const COUNTRY = "gb"; // gb for the UK; change to de, fr, etc. elsewhere
const wait = (s) => new Promise((r) => Timer.schedule(s * 1000, false, r));
const within = (p, s) => Promise.race([p, wait(s).then(() => { throw new Error("no answer in " + s + "s"); })]);
const qp = (u, k) => { const m = new RegExp("[?&]" + k + "=([^&]+)").exec(String(u)); return m ? decodeURIComponent(m[1]) : null; };
const ranHex = (n) => Array.from({ length: n }, () => Math.floor(16 * Math.random()).toString(16)).join("");
const tz = (() => { const o = new Date().getTimezoneOffset(), t = Math.abs(o); return (o < 0 ? "+" : "-") + ("0" + Math.floor(t / 60)).slice(-1); })();
// The device stamp: appId:timestamp XOR the app key, base64. Reused from egmp-bluelink (MIT).
function stamp() {
  const s = APP_ID + ":" + Math.floor(Date.now() / 1000);
  const a = Data.fromString(s).getBytes(), n = Data.fromBase64String(CFB).getBytes(), L = Math.min(a.length, n.length), r = [];
  for (let i = 0; i < L; i++) r.push((a[i] ^ n[i]) & 255);
  return Data.fromBytes(r).toBase64String();
}
const cciHeaders = (device, extra) => Object.assign({ "client-id": "com.kia.oneapp.eu", "client-name": "kia", "client-version": "1.3.3", "client-os-code": "ios", "client-os-version": "27", "client-device-id": device, "client-device-model": "iPhone", "client-notification-provider-type": "IOS_APPSTORE", locale: "EN", timezone: "Europe/London", Accept: "application/json", "Accept-Language": "en", "User-Agent": "okhttp/3.14.9" }, extra || {});
const spaHeaders = (device, token) => ({ "User-Agent": "okhttp/3.14.9", offset: tz, "ccsp-service-id": SVC_ID, "ccsp-application-id": APP_ID, "ccsp-device-id": device, Stamp: stamp(), Authorization: token, "Content-Type": "application/json" });
async function req(url, opt) {
  const r = new Request(url); r.timeoutInterval = 30; r.method = opt.method || "GET"; r.headers = opt.headers;
  if (opt.body !== undefined) r.body = opt.body;
  const text = await r.loadString(); let j = null; try { j = JSON.parse(text); } catch (e) {}
  return { code: r.response ? r.response.statusCode : 0, j: j, text: text };
}
const out = ["Niro EU status test, iOS " + Device.systemVersion()];
const err = (o) => o && o.j && (o.j.error || o.j.errorMessage || (o.j.resMsg && o.j.resMsg.errorMessage) || o.j.message) || (o ? o.code : "?");
const say = async (t, m, yes, no) => { const a = new Alert(); a.title = t; a.message = m; a.addAction(yes || "OK"); if (no) a.addCancelAction(no); return (await a.presentAlert()) === 0; };
async function main() {
  if (!(await say("Niro EU status test", "You'll sign in on Kia's own page. This script never sees your email, password or sign-in code.\n\nIt reads your car's status and sends no commands. After you sign in, the page goes blank or shows an error. Tap Done at the top right.", "Start", "Cancel"))) return;
  // 1. Register a device, with the stamp.
  let device;
  try {
    const d = await within(req(DOM + "/api/v1/spa/notifications/register", { method: "POST", headers: { "User-Agent": "okhttp/3.14.9", offset: tz, "ccsp-service-id": SVC_ID, "ccsp-application-id": APP_ID, Stamp: stamp(), "Content-Type": "application/json" }, body: JSON.stringify({ pushRegId: ranHex(22) + ":" + ranHex(63) + "-" + ranHex(55), pushType: "APNS", uuid: UUID.string().toLowerCase() }) }), 35);
    device = d.j && d.j.resMsg && d.j.resMsg.deviceId;
    out.push("1. Device registered: " + (device ? "yes" : "no (" + err(d) + ")"));
    if (!device) { out.push("Stopped: Kia refused the device registration."); return; }
  } catch (e) { out.push("1. Device registered: failed, " + String(e && e.message || e)); return; }
  // 2. Sign in, in Kia's page.
  let code = null; const w = new WebView();
  w.shouldAllowRequest = (r) => { const c = qp(r.url, "code"); if (c && String(r.url).indexOf(REDIRECT) === 0) { code = c; return false; } return true; };
  try { await w.loadURL("https://" + AUTH + "/auth/api/v2/user/oauth2/authorize?response_type=code&client_id=" + CCI_ID + "&redirect_uri=" + encodeURIComponent(REDIRECT) + "&lang=en&state=ccsp&country=" + COUNTRY); } catch (e) {}
  await w.present(true);
  out.push("2. Signed in and got a code: " + (code ? "yes" : "no"));
  if (!code) { out.push("Stopped: no code came back."); return; }
  // 3. Code to a first token.
  let tok;
  try {
    const t = await within(req(CCI + "/domain/api/v1/auth/token?code=" + encodeURIComponent(code), { method: "POST", headers: cciHeaders(device) }), 35);
    tok = t.j;
    out.push("3. First token: " + (tok && tok.accessToken ? "yes" : "no (" + err(t) + ")"));
    if (!(tok && tok.accessToken)) { out.push("Stopped at the first token."); return; }
  } catch (e) { out.push("3. First token: failed, " + String(e && e.message || e)); return; }
  // 4. First token to a car token.
  let ccs;
  try {
    const h = cciHeaders(device, { Authentication: tok.nonCcsToken || "", authorization: "Bearer " + String(tok.accessToken).replace(/^Bearer\s+/i, "") });
    if (tok.exchangeableAccessToken) { h["exchangeable-token"] = tok.exchangeableAccessToken; h["non-ccs-token"] = tok.nonCcsToken || ""; }
    const x = await within(req(CCI + "/domain/api/v1/auth/token-exchange?serviceType=CCS", { method: "POST", headers: h }), 35);
    const a = x.j && (x.j.accessToken || x.j.ccsAccessToken);
    ccs = a ? "Bearer " + String(a).replace(/^Bearer\s+/i, "") : null;
    out.push("4. Car token: " + (ccs ? "yes" : "no (" + err(x) + ")"));
    if (!ccs) { out.push("Stopped at the car token."); return; }
  } catch (e) { out.push("4. Car token: failed, " + String(e && e.message || e)); return; }
  // 5. The car list.
  let car;
  try {
    const v = await within(req(DOM + "/api/v1/spa/vehicles", { headers: spaHeaders(device, ccs) }), 35);
    const cars = v.j && v.j.resMsg && v.j.resMsg.vehicles || [];
    out.push("5. Cars found: " + cars.length + (cars.length ? " (" + cars.map((c) => (c.type || "?")).join(", ") + ")" : " (" + err(v) + ")"));
    if (!cars.length) { out.push("Stopped: the key reached Kia but found no car."); return; }
    car = cars[0];
  } catch (e) { out.push("5. Cars found: failed, " + String(e && e.message || e)); return; }
  // 6. The car's status. Shows the shape, so we learn what a Niro sends. Long values and the VIN are hidden.
  try {
    const id = car.vehicleId || car.vehicleKey || car.id;
    const s = await within(req(DOM + "/api/v1/spa/vehicles/" + encodeURIComponent(id) + "/ccs2/carstatus/latest", { headers: Object.assign(spaHeaders(device, ccs), { ccuCCS2ProtocolSupport: String(car.ccuCCS2ProtocolSupport || 0) }) }), 40);
    if (!(s.j && s.j.resMsg)) { out.push("6. Status: no (" + err(s) + ")"); return; }
    out.push("6. Status: yes");
    const keys = (o, p, acc) => { if (o && typeof o === "object" && acc.length < 60) Object.keys(o).forEach((k) => { const v = o[k]; if (v !== null && typeof v === "object") keys(v, p.concat(k), acc); else if (/soc|batter|charg|range|dte|distance|odo|door|lock|temp|tire|plug|ratio|remain/i.test(p.concat(k).join("."))) acc.push(p.slice(-2).concat(k).join(".") + ": " + v); }); return acc; };
    out.push(...keys(s.j.resMsg, [], []).slice(0, 40));
  } catch (e) { out.push("6. Status: failed, " + String(e && e.message || e)); }
}
await main();
const hide = (t) => [CFB].reduce((x, v) => x.split(v).join("key"), t).replace(/[A-Za-z0-9+/=_-]{28,}/g, "hidden");
const text = hide(out.join("\n"));
if (await say("Results", text + "\n\nRead it over, then send it back with your country and the year of your Niro.", "Copy", "Close")) Pasteboard.copy(text);
Script.complete();
```

If pasting doesn't work, download `Niro EU status test.scriptable` from this folder and open it in Scriptable.
