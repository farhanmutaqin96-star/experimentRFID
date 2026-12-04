LOOM & LINE SHOPPING TASK  (PRD v0.3, build 0.3.1, single-file version)

FILES (each file contains everything: store, shopping journey, checkout, payment and finish code)
  RFID_Game_A_Self_Checkout.html    Condition A: guided shopping, then self-checkout
                                    ("Scan next item" for each product; each scanned item can be removed).
  RFID_Game_B_Multi_Checkout.html   Condition B: guided shopping, then RFID multi-checkout
                                    ("Scan basket" once; all items and prices appear within about a second,
                                    each can be removed, and Pay goes straight to the finish code).
  Upload both files anywhere on https. You can rename them (e.g. shop1.html and shop2.html) so the
  web address does not reveal the condition.

LINKS FROM QUALTRICS (use a randomiser to send each participant to ONE of these)
  A: https://YOUR-SITE/RFID_Game_A_Self_Checkout.html?pid=${e://Field/ResponseID}
  B: https://YOUR-SITE/RFID_Game_B_Multi_Checkout.html?pid=${e://Field/ResponseID}
  Optional: add &return=<URL-encoded follow-up survey link> to send participants back automatically.
  Testing: open a file without pid to start a fresh test session; add &debug=1 for the debug box.

BASKET
  Seven items, collected in this order for everyone: Basic T-shirt £12.90, Crew socks £5.90,
  Trousers £29.90, Sweatshirt £24.90, then by the checkout: Cap £9.90, Mini pouch £7.90 (small
  accessories wall) and Chocolate bar £1.99 (snack shelf). Starting total £93.39.
  Cap, mini pouch and chocolate bar count as till-side add-ons (addon_* fields).

FINISH CODE
  After paying, participants see a code to copy, for example FINISH-83.50-5-TSRWC
    83.50  total paid (GBP)
    5      number of items bought
    TSRWC  items bought: T T-shirt, S crew socks, R trousers, W sweatshirt, C cap, P mini pouch,
           B chocolate bar
  Nothing bought gives FINISH-0.00-0-NONE. Ask for the code in a Qualtrics text box.

DATA SENT TO THE RETURN LINK (if used; prices in pence)
  pid, cond, cond_src, build, iso, completed, init_n, init_p, final_n, final_p, removed_n, removed_p,
  any_removal, retention, addon_n, addon_removed_n, addon_removed_p, addon_retention,
  other_removed_n, other_removed_p, kept, removed, edits, n_remove, n_restore, scan_clicks,
  scan_ms, checkout_ms, shop_ms, total_ms, code (the finish code), ref
  If the game is embedded in an iframe, it also sends
  window.postMessage({source: 'loom-line-game', type: 'complete', data: {...}}).

PILOT OPTIONS (add to the link)
  hand=medium   skin tone of the hand holding the basket during shopping: light, medium (default), dark,
                or off to show the basket without a hand (e.g. ...&hand=dark).
  slot=2000     ms per item in condition A: the item goes to the scanner, beeps, drops into the bagging area,
                and the next scan is ready straight after (default 2 s per item). Pay appears after the last one.
                Condition B is quick by design: the basket is read in about 1 second and Pay is available
                straight away, with no confirm step. Actual times are logged (scan_ms, checkout_ms).
  reveal=4000   Only used with iso=1: ms after "Scan basket" when the items and total appear.
  iso=1         Mechanism-isolation configuration: both checkouts use the tray, one click, the same sound,
                a window of 7 x slot (14 s by default) and a confirm step; A shows items and prices one by one, B shows all
                items at once with the total only.
  debug=1       Debug box with "Download data (JSON)". reset=1 clears a saved session (testing only).
  endpoint=https://...  Approved secure server that accepts JSON POSTs of the full event log.
                Without it, the full log stays in the participant's browser.

EVENTS LOGGED
  session_start, game_start, scene_view, next, tutorial_end, scripted_collect, checkout_entry,
  checkout_start, scan_start, scan_click, price_reveal, remove, restore (phase: during_scan = before Pay
  appears, after_scan = after Pay appears; items_scanned = items on screen at that moment;
  logged at the click), remove_shown / restore_shown (the moment the list changes: the hand has put the
  item in the Removed items tray, or scanned it again (self-checkout, button "Scan again") or put it back
  in the basket (multi-checkout, button "Put back"); since_click_ms = delay from the click), scan_end, pay_click, pay_cancel, payment_complete, code_copy, survey_handoff,
  resume, exit, error
  Reloading resumes where the participant left off; browser Back after checkout returns to the
  checkout page; payment cannot be recorded twice.
