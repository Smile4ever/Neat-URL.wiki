**Suggested blocked parameters:**

**NOTE:** The parameters/configuration, suggested here, does not represent opinion/suggestion of @Smile4ever (the Neat URL creator) and he can't be responsible for it.

`_encoding, _hsenc, _hsmi, _openstat, _trkparms, !cn@mail.google.com, !cp@*.google.com, $/ref@amazon.*, 77campaign, action_object_*, action_ref_*, action_type_*, adid, AdID, adserverid, adserveroptimizerid, adset_*, adtype, adurl, aff_platform, aff_trace_key, affiliate, AffiliateGuid, algo_expid, algo_pvid, aqs, assetId, assetType, bav, btsid, bvm, callback@bilibili.com, CAMPAIGN, campaign_*, campaignId, CampaignID, clickid, clkulrenc, cn, CNDID, cp, csi, cvid, d@banggood.com, dni, dq, e@linkedin.com, ei@google.*, ek, elq*, ems_l, fb, fb_action_ids, fb_action_types, fb_ref, fb_source, fbclid, feeditemid, first_visit, forward, fromEmail, ga_*, gclid, goalType, gs_gbg, gs_l, gs_mss, gs_rn, gws_rd, hmb_*, iact, icid, ijn, ImpressionGuid, Itemid, kw, li@linkedin.com, lipi, lkid@gearbest.com, loc_, mailid, mbid, mc_*, midToken, mkt_*, ncid, ndsp, nid, nr_email_referer, ORIGIN, p@banggood.com, pbx, pd_rd_*, pf_rd_*, piggiebackcookie, pk_campaign, pk_kwd, position@sourceforge.net, pq, prmd, pubclick, pubid, pv, qs@bing.com, recipientId, ref_, refsrc, rni, RSS*, sc@bing.com, sc_*, sclient, scroll, sei, siteId, source@sourceforge.net, spJobID, spm, spMailingID, spReportId, spUserID, sr_share, stick, subid, tag@amazon.*, tbnid, tctx, terminal_id, trackId, tracking, transAbTest, trk, trkEmail, tt_*, ut, utm_*, ved, vero_*, vet, wid@gearbest.com, ws_ab_test, yclid, yv`

**Suggested URL request types:**

`font, image, imageset, main_frame, media, object, object_subrequest, script, stylesheet, sub_frame, websocket, xbl, xml_dtd, xmlhttprequest, xslt, other`

Removed `beacon, ping` from upper **Suggested URL request types** since I am having those blocked generally over Firefox `about:config` preferences by (source [ghacks-user.js](https://github.com/ghacksuserjs/ghacks-user.js/blob/master/user.js)):
``` js
user_pref("browser.send_pings", false);
user_pref("browser.send_pings.require_same_host", true);
user_pref("beacon.enabled", false);
```

See also https://github.com/Smile4ever/firefoxaddons/issues/112