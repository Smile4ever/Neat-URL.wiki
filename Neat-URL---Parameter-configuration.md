**Suggested blocked parameters:**

`!cn@mail.google.com, !sc@*.googlevideo.com, !sp@*.startpage.com, $/ref@amazon.*, $:, 77campaign, AdID, AffiliateGuid, CAMPAIGN, CampaignID, F@digifot.com, ImpressionGuid, Itemid, N@digifot.com, ORIGIN, RSS*, _encoding, _hsenc, _hsmi, _openstat, _trkparms, action_object_*, action_ref_*, action_type_*, ad_*, adid, adserverid, adserveroptimizerid, adset_*, adtype, adurl, aff_platform, aff_trace_key, affiliate, algo_*, aqs, assetId, assetType, bav, bih, biw, btsid, bvm, callback@bilibili.com, campaignId, campaign_*, clickid, clkulrenc, cn, cp, csi, cvid, d@banggood.com, dni, dpr, dq, e@linkedin.com, ei@google.*, ek, elq*, ems_l, fb, fb_action_ids, fb_action_types, fb_ref, fb_source, fbclid, feature, feeditemid, first_visit, form, forward, fromEmail, ga_*, gclid, goalType, gs_gbg, gs_l, gs_mss, gs_rn, gws_rd, hmb_*, iact, icid, ijn, kw, li@linkedin.com, lipi, lkid@gearbest.com, loc_, mailid, mc_*, midToken, mkt_*, nb, ncid, ndsp, nid, nr_email_referer, num_ads, p@banggood.com, pbx, pd_rd_*, pf_rd_*, piggiebackcookie, pk_campaign, pk_kwd, position@sourceforge.net, pq, prmd, psc, pubclick, pubid, pv, qp, qs@bing.com, recipientId, ref_, refsrc, rni, sc, sc_*, sclient, scm@*.aliexpress.com, scroll, sei, siteId, sk, source@sourceforge.net, sp, spm@*.aliexpress.com, sr, sr_share, stick, subid, tag@amazon.*, tbnid, tctx, terminal_id, trackId, trackid, tracking, trk, trkEmail, tt_*, usegapi, ut, utm_*, ved, vero_*, vet, wid@gearbest.com, wmode, ws_ab_*, yclid, yv`

**Suggested URL request types:**

`font, image, imageset, main_frame, media, object, object_subrequest, script, stylesheet, sub_frame, websocket, xbl, xml_dtd, xmlhttprequest, xslt, other`

Removed `beacon, ping` from upper **Suggested URL request types** since I am having those blocked generally over Firefox `about:config` preferences by:
``` js
user_pref("browser.send_pings", false);
user_pref("browser.send_pings.require_same_host", true);
user_pref("beacon.enabled", false);
```

See also https://github.com/Smile4ever/firefoxaddons/issues/112