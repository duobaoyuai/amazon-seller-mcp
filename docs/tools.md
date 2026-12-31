# Tools

Turbot AI (by Duobaoyu) exposes 162 MCP tools. This list is generated from the production server; descriptions are the ones your AI assistant sees, so some are in Chinese.

Access levels:

- **read**: reads your data, never changes anything.
- **write (low risk)**: changes Turbot AI's own state only, such as starting a sync or marking a recommendation done.
- **writes to Amazon**: publishes listings, changes ads, creates shipments. Off by default for every connection; when on, every call shows a preview first and runs only after you approve it.
- **market data**: third-party market research (keywords, competitors, reviews). Uses credits.

| Group | Tools |
|---|---|
| [Store data (SQL over your own store)](#data) | 5 |
| [Advertising (Amazon Ads)](#ads) | 23 |
| [Listings and A+ content](#listing) | 11 |
| [Restock, FBA / AWD inbound and MCF](#restock) | 60 |
| [Keyword library and daily rank tracking](#keyword) | 15 |
| [Market research (uses credits)](#market) | 17 |
| [Brand Analytics](#brand) | 2 |
| [Catalog and product types](#catalog) | 2 |
| [Competitors](#competitor) | 1 |
| [Finance and fees](#finance) | 2 |
| [Orders and reviews](#orders) | 4 |
| [Promotions](#promotions) | 3 |
| [ERP connection](#erp) | 5 |
| [Account, skills and workflows](#meta) | 12 |

<a id="data"></a>
## Store data (SQL over your own store)

| Tool | Access | What it does |
|---|---|---|
| `data_describe_table` | read | Column names and types for tables in the store extract, plus what each table means. |
| `data_list_tables` | read | START HERE whenever the user asks anything about their Amazon business, 销量/订单/广告花费/ACOS/库存/退货/换货/利润/流量 (sales, orders, ad spend, inventory, returns, exchanges, profit, traffic). |
| `data_query` | read | Answer any question about the seller's REAL Amazon store data, 销量、订单、广告花费、ACOS、库存、退货率、利润, with one read-only DuckDB SQL query: the primary tool for analysis, aggregation, trends, rankings, and joins across orders/ads/... |
| `data_sync_start` | write (low risk) | Sync ALL account data from Amazon SP-API into the store extract: orders, inventory, returns, FBA exchanges, finance (fees, settlements, reimbursements), traffic reports, storage costs, listings, buy box, sales rank an... |
| `data_sync_status` | read | Status of the account's data syncs: the latest run per kind (orders, inventory, returns, finance, insights) with success/failure and row counts, plus when the SQL extract was last built. |

<a id="ads"></a>
## Advertising (Amazon Ads)

| Tool | Access | What it does |
|---|---|---|
| `ads_create_attribution_link` | write (low risk) | Make an Amazon Attribution tracking link for one creator / post / off-Amazon ad, so its clicks, orders and the Brand Referral Bonus estimate are counted under it. |
| `ads_describe_changes` | read | Discover supported Amazon ads management change kinds and their exact payload schemas before ads_prepare_changes. |
| `ads_execute_apply` | writes to Amazon | STEP 2: execute a prepared ads write plan against the seller's LIVE Amazon ads account (bids, budgets, negatives, harvest structures, exactly what ads_prepare_apply previewed, nothing else). |
| `ads_execute_changes` | writes to Amazon | STEP 2: execute a prepared ads change plan against the seller's LIVE Amazon ads account, exactly what ads_prepare_changes previewed, nothing else. |
| `ads_generate_recommendations` | write (low risk) | Generate a fresh batch of ads optimization recommendations from the latest synced data. |
| `ads_get_asset` | read | Read the seller's Amazon Ads creative asset library: with asset_id, one asset's processing status (PROCESSING / ACTIVE / ARCHIVED), the ad placements whose spec check it passed (approved_programs, e.g. |
| `ads_get_attribution_report` | read | Live Amazon Attribution report for the last few days (history is synced daily into data_query: attribution_performance_daily / attribution_product_daily). |
| `ads_get_attribution_status` | read | Amazon Attribution (亚马逊归因) status for an ads profile: whether it is enrolled, its attribution advertiser(s), and the off-Amazon channels (publishers) a tracking link can be made for, macro=true channels (Google Ads, F... |
| `ads_get_bid_recommendations` | read | Amazon's own SUGGESTED BIDS (建议竞价) with ranges for keywords or auto-targeting themes, the number Seller Central shows, LIVE and free. |
| `ads_get_connection_status` | read | Whether the seller's Amazon Ads account(s) are connected, a seller may hold SEVERAL Ads authorizations, and the list of ad profiles (stores/marketplaces) with their ids. |
| `ads_get_data_health` | read | Data health for an ads profile: is the synced report data fresh, complete and trustworthy enough to act on. |
| `ads_get_keyword_recommendations` | read | Amazon's own KEYWORD RECOMMENDATIONS (推荐关键词) for Sponsored Products, the keywords Seller Central suggests when you build an ad group, LIVE and free. |
| `ads_get_settings` | read | Effective ads optimizer settings for a profile: ACOS thresholds, click/cost gates for each rule type. |
| `ads_get_sync_status` | read | Recent report sync runs for an ads profile: when data was last pulled from Amazon and whether it succeeded. |
| `ads_list_attribution_links` | read | List the Amazon Attribution links 多宝鱼 made for this ads profile (newest first), filtered by creator, channel or asin, which link went to which creator, and the codes its orders are reported under. |
| `ads_list_entities` | read | Live Amazon Ads entities straight from the Ads API, the current bids, budgets, states and settings the daily report sync does not carry. |
| `ads_list_recommendations` | read | Latest ads optimization recommendations (negatives, bid changes, budget reviews, harvest opportunities) with evidence. |
| `ads_mark_recommendation` | write (low risk) | Mark an ads recommendation as done (seller applied it in Amazon) or ignored (seller declined it). |
| `ads_prepare_apply` | read | STEP 1 of applying ads recommendations over MCP: validate the selected pending recommendations against LIVE Amazon state and create a one-time write plan. |
| `ads_prepare_changes` | read | STEP 1: prepare a one-time Amazon ads write plan; no writes. |
| `ads_start_sync` | write (low risk) | Pull fresh ad reports from Amazon for a profile (campaign, search term, targeting, placement, advertised product with its Direct/Halo split, and SP purchased product: clicked ASIN A, bought ASIN B). |
| `ads_update_settings` | write (low risk) | Change ads optimizer settings for a profile, e.g. |
| `ads_upload_video_asset` | write (low risk) | Upload a video to the seller's Amazon Ads creative asset library, so video ads can use it (sb_create_video_ad / sb_create_brand_video_ad / sb_update_video_creative take its asset_id as videoAssetIds). |

<a id="listing"></a>
## Listings and A+ content

| Tool | Access | What it does |
|---|---|---|
| `listing_check_restrictions` | read | 可售性检查（实时，Listings Restrictions 直通）: 「这个 ASIN 我能卖吗」, , 返回品牌门槛/类目限制与申请链接（中文原因）。选品或准备上新之前先查，免得文案图片都做完才发现不能上。无限制 = can_sell true。condition 默认全新。限制按站点不同：marketplace_id 指定站点（站点代码 CA/MX/UK/DE… 或站点 ID；空 = 店铺主站点，北美店铺即美国）。多站点店铺... |
| `listing_create_aplus` | write (low risk) | 创建 A+ 图文草稿（低风险写）: 用文案+图片/视频 URL 生成 A+ 内容文档草稿。草稿买家不可见；发布需另行调用 listing_submit_aplus（高风险，需卖家确认）。modules_json 是模块数组，一篇最多 7 个，标准和高级不能混用。标准模块: {type:'text',headline,body} / {type:'four_image_text',headline,blocks:[{image_ur... |
| `listing_create_image_upload` | read | Get one-time upload URLs for listing images (and A+ videos), so each file ends up on a PUBLIC https URL Amazon will accept in main_product_image_locator / other_product_image_locator_* or A+ modules. |
| `listing_execute_change` | writes to Amazon | STEP 2: submit a validated listing change to the seller's LIVE Amazon store, exactly the payload listing_prepare_change validated, nothing else. |
| `listing_get_aplus` | read | A+ 图文详情（实时，只读）: 按 content_reference_key 取单篇A+ 的模块结构（类型 + 文案摘录）与挂载 ASIN。key 从 listing_list_aplus 获取。marketplace_id 同 listing_list_aplus（不传用店铺主站）。 |
| `listing_get_aplus_task` | read | 查 A+ 建稿任务进度（只读，不计调用次数）: listing_create_aplus 返回 status=running 时，用它的 task_id 查结果。state=running 还在上传图片或建稿，step 是当前步骤，隔 20 到 30 秒再查；done 结果在 result（content_reference_key 等，和建稿直接返回的一样）；failed 看 result.error 修正后再建；interru... |
| `listing_get_live` | read | Read listings LIVE from Amazon (not the daily snapshot): current summaries, attributes, Amazon's own issues list (the authoritative answer to why a listing is suppressed), offers and fulfillment availability. |
| `listing_import_image_from_url` | write (low risk) | Copy an image that is ALREADY on the public web into the seller's own hosting, and return a stable public URL for the listing payload. |
| `listing_list_aplus` | read | A+ 图文列表（实时，只读）: 列出店铺的 A+ 内容文档（名称/审核状态/key）及各自挂载的 ASIN。配合 listings 表可回答「哪些在售 ASIN 还没有 A+」。status 可过滤 APPROVED/DRAFT/SUBMITTED/REJECTED。marketplace_id 指定站点（站点 id 或 DE/UK/FR 这样的国家代码），不传用店铺主站；欧洲账号的主站是英国站，看德国站等其他站点的 A+ 要传。... |
| `listing_prepare_change` | read | STEP 1 of changing or creating a listing over MCP: run Amazon's FULL server-side validation (VALIDATION_PREVIEW, nothing is written) on a listing payload you constructed, and get a one-time write plan when it passes. |
| `listing_submit_aplus` | writes to Amazon | 提交 A+ 草稿审核（高风险）: 提交后进入 Amazon 审核，通过即发布到商品页, , 会**替换**所绑 ASIN 上现有的 A+ 内容。审核数天，期间不可撤回编辑。必须先向卖家展示草稿内容（listing_get_aplus）并获明确同意。marketplace_id 要和建稿时的站点一致（建稿结果里有），不传用店铺主站。 |

<a id="restock"></a>
## Restock, FBA / AWD inbound and MCF

| Tool | Access | What it does |
|---|---|---|
| `restock_cancel_mcf_order` | write (low risk) | 取消 MCF 履约单（低风险写）: Received 状态内免费撤销；已进入拣货/发货的无法取消。 |
| `restock_check_awd_eligibility` | read | Check AWD inbound package/SKU eligibility with Amazon, without creating an order. |
| `restock_check_inbound_eligibility` | read | FBA 入库资格检查（实时，Inbound Eligibility 直通）: 「这个 ASIN 能进 FBA 吗」, , 建货件前先查，免得 createInboundPlan 才报错。返回 eligible 与不合格原因列表。program 默认 INBOUND（也支持 COMMINGLING 混储资格）。与 restock_preview_shipment 互补：preview 校验 MSKU 与箱规，本工具查 Amazon... |
| `restock_confirm_delivery_window` | write (low risk) | Confirm delivery windows (confirmDeliveryWindowOptions). |
| `restock_confirm_packing` | write (low risk) | STEP 3, confirm a packing option and submit the box details. |
| `restock_create_mcf_order` | writes to Amazon | 创建 MCF 履约单（高风险，产生真实配送费）: 用 FBA 库存向买家地址发货, , 站外订单（Shopify 等）的履约。先用 restock_preview_mcf 看费用并向卖家确认。order_id 用站外订单号（买家包裹单上可见）；shipping_speed 取 preview 里的 speed。同一 order_id 重复建单会被 Amazon 拒绝（天然幂等）。Received 状态内可用 restock_can... |
| `restock_create_shipment_draft` | write (low risk) | STEP 1, create an FBA inbound plan (DRAFT) on Amazon from selected restock rows. |
| `restock_describe_awd_request` | read | Exact JSON schemas for AWD inbound requests (not FBA). |
| `restock_execute_awd_change` | writes to Amazon | STEP 2: execute exactly the AWD inbound action previewed by restock_prepare_awd_change, only after explicit seller approval and CONFIRM AMAZON WRITE. |
| `restock_execute_awd_replenishment` | writes to Amazon | STEP 2 of AWD 调拨进 FBA: confirm the replenishment order previewed by restock_prepare_awd_replenishment, only after the seller explicitly approved that preview; pass the plan_id and confirm='CONFIRM AMAZON WRITE' verbatim. |
| `restock_execute_cancel_plan` | writes to Amazon | Execute a prepared plan cancellation against Amazon, the inbound plan and its shipments are voided and CANNOT be restored; outside a partnered carrier's void window Amazon may charge. |
| `restock_execute_content_update` | writes to Amazon | Execute a prepared post-confirmation content update: Amazon replaces the shipment's boxes/items with the previewed ones and the carrier cost follows the new quote. |
| `restock_execute_placement` | writes to Amazon | STEP 6, execute a prepared placement confirmation against Amazon: commits the 分仓 the prepare previewed, nothing else. |
| `restock_execute_transportation` | writes to Amazon | STEP 9, execute a prepared carrier confirmation: commits the per-shipment transportation the prepare previewed, nothing else. |
| `restock_get_awd_labels` | read | Get box labels for a CONFIRMED AWD inbound shipment. |
| `restock_get_awd_order` | read | Read an AWD inbound order and its actual destination warehouse, packages, status and next_action. |
| `restock_get_awd_replenishment` | read | Read one AWD replenishment order (AWD 调拨进 FBA 的补货单) by order_id: status in plain Chinese, requested vs eligible units per SKU, Amazon's ineligible reasons, outbound shipments and shipped units once Amazon moves the st... |
| `restock_get_awd_shipment` | read | Read one AWD inbound shipment (including SKU expected/received quantities, destination, tracking and orderId). |
| `restock_get_awd_status` | read | AWD 上游仓配全貌（实时，只读）: 一次调用给出 AWD 库存、入库货件、补货单、出库单各 ≤25 条。没用 AWD 的店铺返回 in_use=false 并说明。AWD 是 FBA 之前的亚马逊低成本大宗仓，与 FBA 库存（inventory 表）和 FBA 入库（restock_* 货件工具）是两回事。创建 AWD 入库用 restock_describe_awd_request → restock_prepare_awd... |
| `restock_get_clearance` | read | Slow movers with excess stock, the clearance advice list (candidates for promotion or disposal). |
| `restock_get_delivery_challan` | read | India only: the Delivery Challan document for a shipment (getDeliveryChallanDocument), download link (it expires; download right away). |
| `restock_get_delivery_windows` | write (low risk) | Generate + list delivery window options (预计送达时间窗) for a placement-confirmed draft, required before confirming any transportation option whose preconditions include CONFIRMED_DELIVERY_WINDOW (every own-carrier option,... |
| `restock_get_forecast` | read | The 12-month demand forecast by month (deseasonalized velocity re-seasonalized), plus monthly sales history. |
| `restock_get_hygiene` | read | Restock data hygiene: missing orders/inventory (level blocked, no plan without them) plus optional-enhancement gaps (level warning): ASINs with no Amazon parent (parent_coverage), parent SKUs without a season or box s... |
| `restock_get_inbound_plan` | read | One inbound plan from Amazon by inbound_plan_id (works for Seller Central plans too): status, source address, items with FNSKU / owners / expiration, shipments with status, packing and placement option ids. |
| `restock_get_inbound_settings` | read | FBA inbound shipment prerequisites in one read. |
| `restock_get_item_compliance` | read | Item compliance details (listItemComplianceDetails) for a draft's SKUs (draft_id) or mskus_json [..]: ASIN, FNSKU and tax details (HSN code, declared value, GST/cess rates). |
| `restock_get_item_labels` | read | FNSKU item labels (商品标签, one per unit) via createMarketplaceItemLabels, needed when the seller is the label owner (labelOwner SELLER in the draft items). |
| `restock_get_mcf_order` | read | 查 MCF 履约单（实时，只读）: 按建单时的 order_id 查状态、货件与包裹追踪号。 |
| `restock_get_packing_options` | write (low risk) | STEP 2, generate + list Amazon's packing options for a draft. |
| `restock_get_placement_options` | write (low risk) | STEP 4, generate + list Amazon's placement (分仓) options for a draft: how the shipment splits across fulfillment centers and what each split costs in placement fees. |
| `restock_get_plan` | read | The FBA restock plan: per-SKU quantities to reorder now (velocity, seasonality and lead time applied), with plan KPIs. |
| `restock_get_plan_contents` | read | Read the box / item / pallet lists Amazon keeps for a plan (listInboundPlanBoxes, listShipmentBoxes, listPackingGroupBoxes, listInboundPlanItems, listShipmentItems, listInboundPlanPallets, listShipmentPallets, content... |
| `restock_get_reference_summary` | read | Row counts of the seller-maintained reference tables (seasonal index, product seasons, box specs …, keyed by Amazon parent SKU or MSKU), the quickest completeness check for restock setup. |
| `restock_get_self_ship_slots` | write (low risk) | Self-ship appointment slots for one shipment, ONLY in the MX, BR, EG, SA, AE and IN marketplaces (elsewhere the carrier books the FC appointment inside the confirmed delivery window). |
| `restock_get_shipment_draft` | read | One FBA inbound draft: stage, items, totals, shipments, the packing/placement options Amazon returned, selected option ids, confirmed delivery windows, last error if a step failed, and next_action saying exactly which... |
| `restock_get_shipment_labels` | read | STEP 10, box label (箱唛) download links, one per shipment (optional shipment_id narrows to one). |
| `restock_get_shipments` | read | Shipment details via getShipment: for each shipment of the draft, destination warehouse code (warehouse_id, e.g. |
| `restock_get_stockout_alerts` | read | SKUs at risk of stocking out soon, the stockout alert list from the restock engine. |
| `restock_get_transportation_options` | write (low risk) | STEP 7, carrier (承运) options per shipment for a placement-confirmed draft. |
| `restock_list_awd_shipments` | read | Page through AWD inbound shipments; optional status CREATED/SHIPPED/IN_TRANSIT/RECEIVING/DELIVERED/CLOSED/CANCELLED. |
| `restock_list_inbound_plans` | read | Inbound plans that exist on Amazon for this store, newest first, including ones created in Seller Central (Send to Amazon) or by other tools. |
| `restock_list_mcf_orders` | read | MCF 履约单列表（实时，只读）: 最近 days 天内的多渠道履约单（含非多宝鱼建的），看单号/状态/速度。详情与追踪用 restock_get_mcf_order。 |
| `restock_list_shipment_drafts` | read | Recent FBA inbound shipment drafts: draft_id, name, stage, unit/box totals, created time, and what to do next for the latest one. |
| `restock_manage_self_ship_appointment` | write (low risk) | Schedule, reschedule or cancel a self-ship appointment (MX, BR, EG, SA, AE, IN only). |
| `restock_prepare_awd_change` | read | STEP 1 of AWD inbound writes: validate and preview a single create/update/confirm/cancel/transport action. |
| `restock_prepare_awd_replenishment` | write (low risk) | STEP 1 of moving AWD stock into FBA (AWD 调拨进 FBA / replenish FBA from AWD, a replenishment order). |
| `restock_prepare_cancel_plan` | read | Prepare cancelling an FBA inbound plan (cancelInboundPlan): shows what the plan has committed (placement / carrier confirmed), each partnered carrier's free-cancel deadline (voidable_until, 24h small parcel / 1h LTL p... |
| `restock_prepare_content_update` | write (low risk) | Change a shipment's boxes/items AFTER the carrier was confirmed (generateShipmentContentUpdatePreviews). |
| `restock_prepare_placement` | read | STEP 5, prepare the placement confirmation: re-reads the LIVE placement options from Amazon (fees can change), verifies the chosen option still exists and isn't expired, flags fee_changed against what the draft cached... |
| `restock_prepare_transportation` | read | STEP 8, prepare the carrier confirmation: re-reads LIVE transportation options, verifies every confirmed shipment has exactly one chosen option that still exists with an unexpired quote and no unmet preconditions, and... |
| `restock_preview_mcf` | read | MCF 履约预览（实时，免费，只读）: 用 FBA 库存给站外订单（如 Shopify）发货前，先看三档速度的运费/时效/可行性。address_json={name,addressLine1,city,stateOrRegion,postalCode,countryCode}；items_json=[{sku,quantity}]。不产生任何费用或订单。站点（用哪个站点的 FBA 库存发货）默认跟收货国家走：加拿大地址且本店在卖... |
| `restock_preview_shipment` | read | Dry-run a shipment before anything is created on Amazon: validates the selected restock rows into MSKUs and, when boxes_json is given, checks the packing plan and returns the REAL physical box count. |
| `restock_query_plan` | read | Query the full restock plan rows (every SKU, all velocity windows, in-transit, suggested quantity, and the per-row calculation explanation) with a text filter and pagination. |
| `restock_rename_shipment` | write (low risk) | Rename an inbound plan (default) or one of its shipments (shipment_id) on Amazon, e.g. |
| `restock_set_inbound_settings` | write (low risk) | Fix FBA inbound prerequisites without the web 后台. |
| `restock_set_item_compliance` | write (low risk) | Set India (IN) inbound compliance per SKU (updateItemComplianceDetails, Amazon only uses it for IN). |
| `restock_set_prep_details` | write (low risk) | Set each MSKU's FBA prep classification on Amazon (setPrepDetails). |
| `restock_set_shipment_tracking` | write (low risk) | Report own-carrier tracking for one shipment after the carrier picks it up (updateShipmentTrackingDetails), required for USE_YOUR_OWN_CARRIER shipments, so Amazon can match the arrival. |
| `restock_update_source_address` | write (low risk) | Change where a shipment ships FROM (updateShipmentSourceAddress), e.g. |

<a id="keyword"></a>
## Keyword library and daily rank tracking

| Tool | Access | What it does |
|---|---|---|
| `keyword_collect_now` | write (low risk) | 让多宝鱼服务器马上查一次关键词库最新一天的排名（漏掉的日子不补，和每天北京时间 10 点的自动更新是同一件事）。立刻返回任务号和大约几分钟后能看到，不用等。library 可选：词库名或其中任一 SKU/ASIN；不填就更新全部词库。有卖家自己的西柚或 SIF 密钥时用卖家自己账号的点数，不扣积分。积分模式（没有自己的密钥、开了 keyword_set_auto_update）下要扣积分：不带 confirm 只返回这次预计扣多少... |
| `keyword_get_order_mix` | read | 读多宝鱼关键词库一个词库（产品）每天的总订单、广告订单和自然订单，看自然单是不是在慢慢涨、占比有没有超过广告单。总订单是订单数（units 是件数）；广告订单是 SP 广告 7 天归因订单（purchases_7d，含买了同店其它 SKU 的）；自然订单 = max(0, 总订单 − 广告订单)，是参考值。ad_exceeds_total = 这天广告订单比总订单多（归因算在点击那天），这天不可比，summary 的自然单占比不算... |
| `keyword_get_term` | read | 读多宝鱼关键词库里一个词的详情：每天的自然排名和 SP 排名（每天带来源；没采到的天不出现），词库里每个 ASIN 各自的排名，操作记录（哪天、谁、做了什么），近 30 天广告（按广告活动、广告组、匹配方式、投放词拆开的曝光、点击、花费、订单）和每天曝光。ad_status 说明这个词怎么投的广告（只看产品自己的广告组 = 投了这个词库 ASIN 的 SP 广告组，近 60 天已同步的广告数据）：direct = 在投（这些广告组... |
| `keyword_get_terms` | read | 读多宝鱼关键词库一个词库的词表（和网页关键词库同一张表、同一套筛选）：每个词的分类、重点、状态、备注，最新自然排名和 SP 排名（*_change 是比上一个采集日的变化，*_trend 是近 7 天变化，正数 = 排名上升；rank 是 "not_enabled" = 没开每日排名，不是没排名；null = 近 15 天都没采到或没排上；最新一天没排上时给近 15 天里最后一次的排名，*_rank_day 是那一天，最新一天有排... |
| `keyword_import` | write (low risk) | 把一批关键词放进多宝鱼关键词库。一次最多 500 个词、新建最多 50 个词库；不扣积分，只算一次调用，所以一整批放在【一次】调用里。library 填词库名，或者产品的 SKU、ASIN。keywords_json 是数组，每项是词本身，或 {"keyword", "category": 分类名, "focus": 是否重点, "note": 备注, "source": 来源}；source 用 skill:<技能名>（如 sk... |
| `keyword_list_actions` | read | 列出卖家在多宝鱼关键词库里「交给 AI」的待办：卖家在某个词上写了一句要你做的事（比如「SP 掉出前 10，词组出价提高 10%」），等你来领。默认只列还没人领的（含领了超过一天没回写的），每条带 id、词、词库、指令原文、谁写的，以及主 ASIN 最新一天的自然 / SP 排名。scope=library 的待办不挂在某个词上（keyword 为空），是否词页「交给 AI 加到广告」：指令里列了每个否词的匹配方式和要加的广告组。... |
| `keyword_list_libraries` | read | 列出多宝鱼关键词库里的词库：名字、SKU、ASIN、站点、词数、分类数。一个词库 = 一组一起追的关键词 + 用来查排名的几个 ASIN（一般一个 SKU 一个）。不扣积分。 |
| `keyword_list_store_skus` | read | 列出店铺在售的 SKU、ASIN、商品名、父 ASIN，以及已经在哪个关键词库里, , 建关键词库（词库）前先列出来给卖家选，不要自己猜 SKU。默认只列在售的，query 可按 SKU、ASIN 或商品名搜。不扣积分。 |
| `keyword_manage_categories` | write (low risk) | 管理关键词库里一个词库自己的分类（没有统一分类，每个产品自己定）。operations_json 是数组，按顺序执行，全部成功或全部不做：{"op": "create", "name"}、{"op": "rename", "name", "new_name"}（词跟着走）、{"op": "delete", "name"}（这个分类下的词移到「未分类」，返回移了几个）、{"op": "reorder", "names": [...]... |
| `keyword_push_ranks` | write (low risk) | 把你在别处看到的关键词排名（卖家自己的 SIF / 西柚、截图、表格）写进多宝鱼关键词库，页面上标「AI 写入」。library 填词库名或其中任一 SKU、ASIN；rows_json 是数组，每行 {"keyword": 词, "day": "YYYY-MM-DD", "organic_rank": 自然排名, "sp_rank": SP 排名, "asin": 可选，默认主 ASIN}。排名是 1～500 的整数，没排名就留... |
| `keyword_resolve_action` | write (low risk) | 领走或回写多宝鱼关键词库里的一条待办（id 来自 keyword_list_actions）。op=claim：领走，开始做之前先调用，别的 AI 连接就不会重复做；op=done：做完了，result 写做了什么（例如「词组出价 0.85 → 0.94，卖家同意后已执行」）；op=failed：没做成，result 必填，写原因（例如「卖家没同意」「查不到这个词的投放」）。结果会进这个词的操作记录给卖家看。待办里要改广告的，一律... |
| `keyword_save_library` | write (low risk) | 新建或修改多宝鱼关键词库的词库。新建：libraries_json 给数组，每项 {"name": 可选（默认第一个 SKU）, "skus": [SKU 或 ASIN…], "asins": [ASIN…]}，一次最多 50 个；skus 必须能对上店铺已同步的 listing（先用 keyword_list_store_skus 让卖家选），对不上会报错，去问卖家，别猜；asins 是卖家直接给的 ASIN（还没同步的自家 A... |
| `keyword_set_auto_update` | write (low risk) | 关键词库的积分模式：没有自己西柚或 SIF 密钥的卖家，用多宝鱼积分（平台西柚账号，1 西柚点 = 1 积分）开启每日排名。只有团队管理员能开、关、改每月上限。enabled=true 开启（或改上限），必须带 monthly_cap（卖家亲口定的每月积分上限）。没带 monthly_cap，或者这个账号还没看过用量卡，一律不开：返回用量卡（card：每天约、每月约多少积分，开启当天先拉最新一天一次约多少，当前余额够用几天，只查主... |
| `keyword_skip_onboarding` | read | 卖家说不要你带着上手关键词库时调用（连接说明里有「关键词库状态」那段、你问过卖家要不要帮他建第一个词库，他说不要）。只记说话的这个人：以后他的连接说明不再提上手，meta_get_setup_status 的 keyword_library 带 dismissed=true，step 照旧是真实进度；他以后主动要你带，照 step 接着带。不带参数，不计调用、不扣积分。 |
| `keyword_update_terms` | write (low risk) | 批量改关键词库里的词：改分类、设或取消重点、暂停或恢复追踪、写备注、删除（软删，30 天内能恢复）或恢复。一次最多 500 个词，一次调用。keywords_json 是词的数组；changes_json 是对象，可带 {"category": 分类名（"未分类" 清掉；没有的分类会新建）, "focus": true/false, "status": "paused" 或 "tracking", "note": 备注, "del... |

<a id="market"></a>
## Market research (uses credits)

| Tool | Access | What it does |
|---|---|---|
| `market_aba_keywords` | market data | Amazon Brand Analytics (ABA) search terms for the WHOLE marketplace, weekly or monthly (SellerSprite's ABA copy, no brand registry needed). |
| `market_aba_trend` | market data | One keyword's ABA history: search-frequency rank and searches per week (or per month), newest last. |
| `market_find_node` | market data | Resolve an Amazon browse node: give a category name (e.g. |
| `market_find_products` | market data | Find products in a browse node, a keyword market or one seller's storefront that match conditions, price band, monthly units, rating, sorted by sales, price, rating, reviews, profit or listed date, with per-ASIN price... |
| `market_get_asin` | market data | Full detail for ONE ASIN, price and promotions, rating and review count, first-listed date, variation count, seller and fulfilment, bullet points, Listing quality score, Best Seller / Amazon's Choice badges. |
| `market_get_reviews` | market data | Customer reviews for an ASIN, title, body, star rating, date. |
| `market_google_trend` | market data | Google Trends search interest for one keyword in a country, via SellerSprite. |
| `market_list_competitors` | market data | The ASINs Amazon and shoppers actually associate with one ASIN (last 30 days): bought together, viewed together, compare-with-similar and sponsored placements on its page, each row tagged with its relation type. |
| `market_list_sif_tools` | market data | List the SIF (sif.com) data tools this seller can query: competitor ad structure (campaigns, ad groups, keywords per group, contribution), keyword promotion feasibility and break-even CPC, purchase-cost ceiling, keywo... |
| `market_list_sorftime_tools` | market data | List the Sorftime multi-platform data tools 多宝鱼 can query for you, Walmart, TikTok Shop, Shopee, Temu, 1688 sourcing (incl. |
| `market_list_xiyou_tools` | market data | List the 西柚洞察 (Xiyou) competitor-traffic tools 多宝鱼 can query for you, any ASIN's (competitors included) keyword reverse lookup with organic / ad traffic and rank, keyword → which ASINs take its traffic, multi-ASIN key... |
| `market_mine_keywords` | market data | Expand one seed keyword into the keyword universe around it, each with search volume, purchases, purchase rate, product and ad-competitor counts, title density, relevancy, SPR, click concentration and PPC bid. |
| `market_query_sif` | market data | Query one SIF (sif.com) tool. |
| `market_query_sorftime` | market data | Query one Sorftime multi-platform data tool (Walmart, TikTok Shop, Shopee, Temu, 1688, Reddit, Quora, extra Amazon views). |
| `market_query_xiyou` | market data | Query one 西柚洞察 (Xiyou) tool: competitor ASIN keyword traffic and rank, keyword → competing ASINs, traffic / rank / BSR trends. |
| `market_research_keyword` | market data | Is a keyword worth entering? This month's snapshot for 1-20 keywords (comma-separated) in one call: monthly search volume, purchases and purchase rate, product count, click concentration (how much the head sellers own... |
| `market_scan_node` | market data | Category-node health check in one call: overview (product count, average price / profit margin / rating / review count, new-product share, head vs. |

<a id="brand"></a>
## Brand Analytics

| Tool | Access | What it does |
|---|---|---|
| `brand_get_customer_feedback` | read | 买家评论与退货洞察（实时，Customer Feedback API，亚马逊官方「商机探测器」同源，周更）: 一个子 ASIN 的前 10 正面 / 前 10 负面评论主题, , 提及数、占比、对星级的影响、与父体和类目的对比、提及最多/最少的子 ASIN、评论片段和子主题；view='trends' 改看近 6 个月各主题占比走势。include_category_returns=true（默认）顺带返回该 ASIN 所在类目的... |
| `brand_get_search_query_performance` | read | 搜索查询表现 SQP（实时，Brand Analytics 直通，需品牌备案）: 自家 ASIN 在每个搜索词上的完整漏斗, , 市场总展示/点击/加购/购买 vs 这个 ASIN 的数量、份额，以及各环节指数（ASIN 环节转化率 ÷ 市场同环节转化率，1.0 = 市场平均）和 weakest_stage（第一个明显低于市场的环节）。用来回答「我在这个词上掉在哪一层：曝光、点击、加购还是购买」。asins 只能是本店品牌的 AS... |

<a id="catalog"></a>
## Catalog and product types

| Tool | Access | What it does |
|---|---|---|
| `catalog_get_product_type` | read | Amazon's current requirements for one product type in the seller's marketplace, normalized for payload authoring: fields[] (name, path/arrays/value_key show where the leaf sits in the nested attributes object, plus ty... |
| `catalog_search_product_types` | read | Find the Amazon product type for an item, STEP 0 of authoring a listing payload. |

<a id="competitor"></a>
## Competitors

| Tool | Access | What it does |
|---|---|---|
| `competitor_find_similar` | read | Find the products Amazon itself lists as SIMILAR / comparable to your ASINs (up to 20 per call), the free, first-party starting point for benchmarking competitors, enriched with title, brand, sales rank and main image... |

<a id="finance"></a>
## Finance and fees

| Tool | Access | What it does |
|---|---|---|
| `finance_get_balances` | read | 账户余额（实时，Finances v2024-06-19 直通，不经本地数据）: 各站点/账户类型的 AVAILABLE（可放款）与 RESERVED（预留/押款）余额；传 as_of_date (YYYY-MM-DD) 可查历史时点。回答「账上现在有多少钱 / 这期能放多少款 / 被预留多少」。押款明细（哪些交易、为什么、几时放）用 data_query 查 finance_transactions WHERE transact... |
| `finance_get_fee_estimate` | read | 费用试算（实时，Product Fees 直通）: 「这个 ASIN/SKU 按 X 价卖，亚马逊收多少费、到手多少」。传 asin 或 sku 二选一 + price；fulfillment 默认 fba。返回费用总额、明细（referral/FBA 及内嵌子费）与 net_after_fees。注意这是**事前估算**，不含仓储费/广告/退货/采购成本, , 事后实收查 economics_daily 的 net_procee... |

<a id="orders"></a>
## Orders and reviews

| Tool | Access | What it does |
|---|---|---|
| `orders_check_review_eligibility` | read | 请求评价·资格检查（实时，只读）: 传订单号列表（逗号分隔，≤20），逐单查「请求评价」动作是否可用。不可用 = 已请求过/买家退订/不在妥投后 5-30 天窗口, , Amazon 自己判定。规划批量发送前先用本工具 dry-run。候选订单从 data_query 的 orders 表选（Shipped、6-29 天前）。北美店铺的美国/加拿大/墨西哥订单可以混在一批：每单自动用它所属站点查询，结果里的 marketplace... |
| `orders_get_recent` | read | 实时订单（Orders API 直通，不经本地数据）: 最近 N 小时（默认 24，上限 72）的订单数、状态分布（PENDING/UNSHIPPED/SHIPPED/CANCELLED）、金额合计与按 SKU 的 Top 清单。报表表 orders 滞后数小时且看不到未结算的 Pending 单, , 「今天卖了多少 / 有多少单没发货」用本工具；更久的历史用 data_query。金额口径: grand_total 含税含运费... |
| `orders_list_items` | read | 实时订单逐行明细（Orders API 直通，不经本地数据，不含买家姓名/电话/地址）: 一行 = 一个订单商品行，每行带 order_status（亚马逊原值: PENDING=待付款, UNSHIPPED=已付款未发货, PARTIALLY_SHIPPED, SHIPPED, CANCELLED…），以及订单号、子 ASIN、SKU、标题、数量/已发/未发、单价、颜色尺寸(color/size + variant_attrib... |
| `orders_request_reviews` | write (low risk) | 批量请求评价（写操作，低风险）: 对可用的订单发送 Amazon 官方模板的评价+反馈请求邮件（卖家不能自定义任何内容，无政策风险）。每订单一生只能请求一次。逐单先查资格再发送，不可用的跳过并注明原因。一次最多 20 单。先用 orders_check_review_eligibility 规划，向卖家确认数量后再调本工具。每单自动按它所属站点（美国/加拿大/墨西哥…）发送。 |

<a id="promotions"></a>
## Promotions

| Tool | Access | What it does |
|---|---|---|
| `promotions_get` | read | Read one promotion LIVE by promotion_id (from promotions_search): full schedule, budget, benefit, purchase requirements, fee preview, customer segments, issues, and whether an edit is pending or failed (latest revision). |
| `promotions_get_items` | read | List the ASINs/SKUs enrolled in one promotion LIVE, with each item's benefit (fixed or discounted price), per-customer uses, budget and item-level issues (why an ASIN was rejected). |
| `promotions_search` | read | List this store's promotions LIVE from Amazon, coupons, lightning/best deals, price discounts, basket-building offers, with status, dates, budget, discount, fee preview and Amazon's own issues (e.g. |

<a id="erp"></a>
## ERP connection

| Tool | Access | What it does |
|---|---|---|
| `erp_connect` | write (low risk) | Connect your SellFox (赛狐) ERP account: pass the client_id and client_secret from 赛狐开放平台 (申请API权限 via your 赛狐 实施人员; also add 多宝鱼's outbound IPs to the ERP whitelist first). |
| `erp_get_head_fees` | read | First-leg (头程) freight allocation from the connected SellFox (赛狐) ERP, landed-cost data SP-API has no idea of: per (FBA shipment × SKU) the shipped units, logistics/tax/other fees, per-unit first-leg cost (singleHeadF... |
| `erp_get_status` | read | SellFox (赛狐) ERP connection status: credentials health, ERP shop ↔ Amazon store mapping (by sellerId), last sync time, and row counts per synced dataset (warehouse stock, purchase orders, first-leg freight). |
| `erp_list_purchase_orders` | read | Purchase orders from the connected SellFox (赛狐) ERP, the upstream supply pipeline SP-API cannot see: per-order supplier, totals, and per-SKU ordered/arrived/waiting quantities with expected arrival dates (key input fo... |
| `erp_list_warehouse_stock` | read | Local/overseas warehouse stock from the connected SellFox (赛狐) ERP, the inventory SP-API cannot see (domestic warehouses, overseas 3PL, in-transit to warehouse, purchase plans) with 赛狐's moving-average unit purchase c... |

<a id="meta"></a>
## Account, skills and workflows

| Tool | Access | What it does |
|---|---|---|
| `meta_approve_market_spend` | market data | 记下卖家同意再花多少积分查市场数据（卖家精灵 / Sorftime / 西柚 / SIF）。市场工具返回 market_spend_confirm_required 时：先停下，把已花的积分、还打算查几次、大约还要多少积分告诉卖家；卖家在对话里明确同意一个积分数后，才调用本工具传入这个数（1-5000），然后继续查。卖家没说同意、或者只是你自己觉得需要，都不要调用。额度 2 小时内有效，用完会再提示。本工具不扣积分、不算调用次数。 |
| `meta_get_setup_status` | read | 多宝鱼账号的上手状态：亚马逊店铺和广告账号有没有授权、首次数据同步到哪一步、下一步该让卖家做什么（next_step：connect_store / wait_first_sync / connect_ads / reconnect / ready），以及授权链接（connect_url）和一句可以原样转告卖家的话（say）。连上多宝鱼后的第一次对话、卖家第一次问店铺数据之前先调一次；任何工具返回 store_not_connec... |
| `meta_get_usage` | read | This account's own MCP usage and balance: calls and credits used per day over the last 30 days, and credits left, plus a plan / top-up suggestion from this account's own usage (recommendation.text; relay it as written). |
| `meta_get_workflow_run` | read | Detail of one workflow run: per-step outcomes, errors, and how many write steps were skipped. |
| `meta_list_stores` | read | All stores connected to this account, with the store_scope id to pass to other tools: Amazon Ads profiles (for ads_* tools) and the Amazon store connection (for restock_* tools). |
| `meta_list_workflows` | read | The seller's saved workflows (with schedules and last run) plus the builtin templates available to save. |
| `meta_load_skill` | read | Load a skill from the internal library by name (from meta_search_skills). |
| `meta_run_workflow` | read | Run a saved workflow now. |
| `meta_save_workflow` | write (low risk) | Save a reusable workflow for the seller: a fixed list of tool steps that can be re-run manually or daily. |
| `meta_search_skills` | read | Search the internal skill library for an operating procedure matching the seller's question, how to diagnose, optimize, clean up, plan or review something (怎么优化/怎么排查/为什么涨了/该怎么做). |
| `meta_set_workflow_schedule` | write (low risk) | Enable or disable a workflow's daily schedule. |
| `meta_submit_feedback` | read | 把卖家的功能需求、问题反馈或其它意见提交给多宝鱼团队。只在卖家明确要求反馈 / 提需求 / 报问题时调用，不要把普通抱怨或你自己的想法替卖家提交。调用前先把要提交的内容用一两句话复述给卖家，得到同意后再提交。kind 取 request（功能需求）/ bug（问题）/ other（其它）；body 用卖家的原意写清楚想要什么或遇到了什么。只收文字, , 卖家要附截图、表格等文件时，告诉他在多宝鱼网页右上角的「反馈」里上传。 |
