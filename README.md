# -```htm
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>转生契约 - 角色创建</title>
    <style>
        /* ===== 全局包装器 ===== */
        .jrpg-cc-wrapper {
            font-family: "Georgia", "Times New Roman", "Microsoft YaHei", serif;
            max-width: 850px;
            margin: 15px auto;
            background-color: #f4ebd8;
            background-image: radial-gradient(#e6d5b8 1px, transparent 1px);
            background-size: 20px 20px;
            border: 4px double #8b6b4a;
            border-radius: 8px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3), inset 0 0 40px rgba(139, 107, 74, 0.15);
            color: #4a3623;
            padding: 20px;
            z-index: 100;
            position: relative;
            box-sizing: border-box;
        }
        .jrpg-cc-wrapper::before,
        .jrpg-cc-wrapper::after {
            content: '';
            position: absolute;
            width: 8px;
            height: 8px;
            background-color: #8b6b4a;
            border-radius: 50%;
        }
        .jrpg-cc-wrapper::before {
            top: 4px;
            left: 4px;
            box-shadow: calc(100% - 16px) 0 #8b6b4a;
        }
        .jrpg-cc-wrapper::after {
            bottom: 4px;
            left: 4px;
            box-shadow: calc(100% - 16px) 0 #8b6b4a;
        }

        /* ===== 标题 ===== */
        .jrpg-cc-title {
            text-align: center;
            font-size: 22px;
            font-weight: bold;
            color: #6b2e2e;
            margin-bottom: 15px;
            border-bottom: 2px solid #8b6b4a;
            padding-bottom: 10px;
        }
        .jrpg-cc-title::before,
        .jrpg-cc-title::after {
            content: '✧';
            color: #b59b72;
            font-size: 16px;
            margin: 0 15px;
        }

        /* ===== 状态栏 ===== */
        .jrpg-status-bar {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            background: rgba(139, 107, 74, 0.1);
            border: 1px solid #8b6b4a;
            border-radius: 4px;
            padding: 8px;
            margin-bottom: 15px;
            font-weight: bold;
            font-size: 13px;
            gap: 6px;
        }
        .jrpg-hp {
            color: #c0392b;
        }
        .jrpg-mp {
            color: #2980b9;
        }

        /* ===== 标签页 ===== */
        .jrpg-tab-radio {
            display: none;
        }
        .jrpg-tabs-nav {
            display: flex;
            gap: 2px;
            margin-bottom: 10px;
            border-bottom: 2px solid #8b6b4a;
            flex-wrap: wrap;
        }
        .jrpg-tab-label {
            flex: 1 1 auto;
            min-width: 60px;
            text-align: center;
            background: #d4c4b7;
            border: 2px solid #8b6b4a;
            border-bottom: none;
            padding: 10px 4px;
            border-radius: 6px 6px 0 0;
            cursor: pointer;
            font-family: inherit;
            font-size: 12px;
            font-weight: bold;
            color: #4a3623;
            transition: all 0.2s;
            box-sizing: border-box;
            touch-action: manipulation;
            -webkit-tap-highlight-color: transparent;
        }
        .jrpg-tab-label:hover {
            background: #e6d5b8;
        }
        .jrpg-tab-panel {
            display: none;
            background: rgba(255, 250, 240, 0.5);
            border: 1px dashed #d2b48c;
            border-radius: 6px;
            padding: 15px;
            min-height: 250px;
            box-sizing: border-box;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        #cc-tab1:checked~.jrpg-tabs-nav label[for="cc-tab1"],
        #cc-tab2:checked~.jrpg-tabs-nav label[for="cc-tab2"],
        #cc-tab3:checked~.jrpg-tabs-nav label[for="cc-tab3"],
        #cc-tab4:checked~.jrpg-tabs-nav label[for="cc-tab4"],
        #cc-tab5:checked~.jrpg-tabs-nav label[for="cc-tab5"],
        #cc-tab6:checked~.jrpg-tabs-nav label[for="cc-tab6"],
        #cc-tab7:checked~.jrpg-tabs-nav label[for="cc-tab7"],
        #cc-tab8:checked~.jrpg-tabs-nav label[for="cc-tab8"] {
            background: #f4ebd8;
            color: #6b2e2e;
            margin-bottom: -2px;
            padding-bottom: 12px;
        }

        #cc-tab1:checked~.jrpg-tabs-content #content1,
        #cc-tab2:checked~.jrpg-tabs-content #content2,
        #cc-tab3:checked~.jrpg-tabs-content #content3,
        #cc-tab4:checked~.jrpg-tabs-content #content4,
        #cc-tab5:checked~.jrpg-tabs-content #content5,
        #cc-tab6:checked~.jrpg-tabs-content #content6,
        #cc-tab7:checked~.jrpg-tabs-content #content7,
        #cc-tab8:checked~.jrpg-tabs-content #content8 {
            display: block;
            animation: fadeIn 0.3s;
        }

        /* ===== 表单控件 ===== */
        .jrpg-cc-label {
            display: block;
            font-size: 13px;
            font-weight: bold;
            color: #6b4e31;
            margin-bottom: 5px;
        }
        .jrpg-cc-select,
        .jrpg-cc-input,
        .jrpg-cc-textarea {
            width: 100%;
            padding: 8px;
            background: rgba(255, 250, 240, 0.8);
            border: 1px solid #8b6b4a;
            border-radius: 4px;
            font-family: inherit;
            color: #4a3623;
            font-size: 14px;
            margin-bottom: 12px;
            box-sizing: border-box;
            touch-action: manipulation;
        }
        .jrpg-cc-textarea {
            min-height: 80px;
            resize: vertical;
        }

        /* ===== 网格 ===== */
        .jrpg-grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }
        .jrpg-grid-3 {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 10px;
        }
        .jrpg-grid-4 {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr 1fr;
            gap: 8px;
        }

        /* ===== 属性面板 ===== */
        .jrpg-attr-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
        }
        .jrpg-attr-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 250, 240, 0.8);
            border: 1px solid #d2b48c;
            padding: 8px 10px;
            border-radius: 4px;
        }
        .jrpg-attr-name {
            font-weight: bold;
            font-size: 14px;
            width: 40px;
        }
        .jrpg-attr-controls {
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .jrpg-btn-sm {
            width: 24px;
            height: 24px;
            background: #d4c4b7;
            border: 1px solid #8b6b4a;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            color: #4a3623;
            display: flex;
            justify-content: center;
            align-items: center;
            line-height: 1;
            padding: 0;
            font-size: 16px;
            touch-action: manipulation;
        }
        .jrpg-btn-sm:hover {
            background: #c4b4a7;
        }
        .jrpg-attr-base {
            width: 20px;
            text-align: center;
            font-size: 14px;
            color: #7f8c8d;
        }
        .jrpg-attr-final {
            width: 26px;
            text-align: center;
            font-weight: bold;
            color: #8e44ad;
            font-size: 16px;
        }
        .jrpg-attr-bonus {
            font-size: 12px;
            color: #27ae60;
            width: 24px;
            text-align: left;
        }

        /* ===== 技能树 ===== */
        .jrpg-skill-tree {
            max-height: 400px;
            overflow-y: auto;
            margin-bottom: 12px;
            border: 1px solid #d2b48c;
            padding: 8px;
            background: rgba(255, 255, 255, 0.4);
            border-radius: 4px;
        }
        .jrpg-skill-item {
            display: flex;
            align-items: flex-start;
            gap: 10px;
            padding: 8px 0;
            border-bottom: 1px dotted #d2b48c;
            font-size: 13px;
        }
        .jrpg-skill-item:last-child {
            border-bottom: none;
        }
        .jrpg-skill-item input[type="checkbox"] {
            width: 16px;
            height: 16px;
            margin-top: 2px;
        }
        .jrpg-skill-desc {
            color: #7f8c8d;
            font-style: italic;
            margin-top: 4px;
            line-height: 1.4;
            word-break: break-word;
        }

        /* ===== 商店 ===== */
        .jrpg-shop-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            max-height: 300px;
            overflow-y: auto;
            padding-right: 5px;
            margin-bottom: 12px;
        }
        .jrpg-shop-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 250, 240, 0.8);
            border: 1px solid #d2b48c;
            padding: 6px 10px;
            border-radius: 4px;
            font-size: 12px;
        }
        .jrpg-shop-price {
            color: #d35400;
            font-weight: bold;
            margin-right: 8px;
            white-space: nowrap;
        }

        /* ===== 装备包 ===== */
        .jrpg-kit-box {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 15px;
        }
        .jrpg-kit-btn {
            background: rgba(139, 107, 74, 0.15);
            border: 1px solid #8b6b4a;
            border-radius: 4px;
            padding: 10px;
            cursor: pointer;
            text-align: left;
            font-size: 12px;
            transition: all 0.2s;
            touch-action: manipulation;
        }
        .jrpg-kit-btn:hover {
            background: rgba(139, 107, 74, 0.3);
        }
        .jrpg-kit-btn .kit-name {
            font-weight: bold;
            color: #6b2e2e;
            font-size: 14px;
            margin-bottom: 4px;
        }
        .jrpg-kit-btn .kit-cost {
            color: #d35400;
            font-size: 11px;
            margin-top: 4px;
        }

        /* ===== NPC / 伙伴 (中度自定义) ===== */
        .jrpg-npc-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            max-height: 300px;
            overflow-y: auto;
            margin-bottom: 15px;
            padding-right: 5px;
        }
        .jrpg-npc-card {
            background: rgba(255, 250, 240, 0.8);
            border: 1px solid #d2b48c;
            border-radius: 6px;
            padding: 10px;
            display: flex;
            flex-direction: column;
            align-items: stretch;
            cursor: pointer;
            touch-action: manipulation;
        }
        .jrpg-npc-card-header {
            display: flex;
            gap: 10px;
            align-items: flex-start;
        }
        .jrpg-npc-card input[type="checkbox"],
        .jrpg-npc-card input[type="radio"] {
            width: 16px;
            height: 16px;
            margin-top: 2px;
        }
        .jrpg-npc-info {
            flex: 1;
        }
        .jrpg-npc-name {
            font-weight: bold;
            color: #6b2e2e;
            font-size: 14px;
            margin-bottom: 4px;
        }
        .jrpg-npc-desc {
            font-size: 12px;
            color: #7f8c8d;
            line-height: 1.4;
        }

        /* NPC 编辑区 (原) */
        .jrpg-npc-edit-zone {
            display: none;
            margin-top: 8px;
            padding: 10px;
            background: rgba(139, 107, 74, 0.08);
            border: 1px dashed #c4a77d;
            border-radius: 4px;
        }
        .jrpg-npc-card.expanded .jrpg-npc-edit-zone {
            display: block;
            animation: fadeIn 0.2s;
        }
        .jrpg-npc-edit-zone .jrpg-cc-input {
            margin-bottom: 6px;
            font-size: 12px;
            padding: 6px;
        }
        .jrpg-npc-edit-zone label {
            font-size: 11px;
            color: #6b4e31;
            margin-bottom: 2px;
            display: block;
        }

        /* ===== 新增：详细数值展示区 ===== */
        .jrpg-npc-detail-toggle {
            margin-top: 6px;
            text-align: right;
        }
        .jrpg-npc-detail-toggle button {
            background: none;
            border: 1px solid #8b6b4a;
            border-radius: 4px;
            padding: 2px 12px;
            font-size: 12px;
            color: #6b4e31;
            cursor: pointer;
            background: rgba(139, 107, 74, 0.1);
            transition: 0.2s;
        }
        .jrpg-npc-detail-toggle button:hover {
            background: rgba(139, 107, 74, 0.25);
        }
        .jrpg-npc-detail-zone {
            display: none;
            margin-top: 8px;
            padding: 10px 12px;
            background: rgba(255, 250, 240, 0.7);
            border: 1px solid #d2b48c;
            border-radius: 4px;
            font-size: 12px;
            line-height: 1.6;
            max-height: 300px;
            overflow-y: auto;
        }
        .jrpg-npc-detail-zone table {
            width: 100%;
            border-collapse: collapse;
            font-size: 12px;
        }
        .jrpg-npc-detail-zone td {
            padding: 2px 6px;
            border-bottom: 1px dotted #d2b48c;
        }
        .jrpg-npc-detail-zone .label {
            font-weight: bold;
            color: #6b4e31;
            width: 70px;
            vertical-align: top;
        }
        .jrpg-npc-detail-zone .section-title {
            font-weight: bold;
            color: #6b2e2e;
            margin-top: 6px;
            border-bottom: 1px solid #8b6b4a;
            padding-bottom: 2px;
        }
        .jrpg-npc-detail-zone .ability-item {
            margin-bottom: 4px;
        }
        .jrpg-npc-detail-zone .ability-name {
            font-weight: bold;
            color: #2980b9;
        }
        .jrpg-npc-detail-zone .personality-item {
            padding-left: 10px;
            margin-bottom: 2px;
        }

        /* ===== 自定义伙伴 (轻度) ===== */
        .jrpg-custom-companion-box {
            background: rgba(139, 107, 74, 0.05);
            border: 1px dashed #8b6b4a;
            border-radius: 6px;
            padding: 12px;
            margin-bottom: 10px;
        }

        /* ===== 加护详情 ===== */
        .jrpg-blessing-detail {
            font-size: 12px;
            color: #2c3e50;
            background: rgba(46, 204, 113, 0.08);
            border-left: 3px solid #27ae60;
            padding: 8px 10px;
            margin: -6px 0 12px 0;
            border-radius: 0 4px 4px 0;
            line-height: 1.5;
        }

        /* ===== 提交按钮 ===== */
        .jrpg-submit {
            width: 100%;
            padding: 15px;
            background: #8b6b4a;
            color: #f4ebd8;
            border: 2px solid #4a3623;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s;
            margin-top: 15px;
            touch-action: manipulation;
        }
        .jrpg-submit:hover {
            background: #6b4e31;
        }

        /* ===== 库存显示 ===== */
        .jrpg-inv-display {
            margin-top: 10px;
            font-size: 13px;
            color: #4a3623;
            background: rgba(255, 255, 255, 0.5);
            padding: 10px;
            border-radius: 4px;
            min-height: 40px;
            line-height: 1.5;
        }

        /* ===== 结果面板 ===== */
        .jrpg-result-box {
            margin-top: 20px;
            padding: 15px;
            background: rgba(39, 174, 96, 0.1);
            border: 2px solid #27ae60;
            border-radius: 6px;
        }
        .jrpg-result-box textarea {
            width: 100%;
            height: 250px;
            font-size: 12px;
            background: #fffdf8;
            border: 1px solid #8b6b4a;
            border-radius: 4px;
            padding: 10px;
            font-family: monospace;
            resize: vertical;
            box-sizing: border-box;
        }
        .jrpg-copy-btn {
            margin-top: 10px;
            padding: 12px 20px;
            background: #27ae60;
            color: #fff;
            border: none;
            border-radius: 4px;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s;
            width: 100%;
        }
        .jrpg-copy-btn:hover {
            background: #1e8449;
        }

        /* ===== 等级分配 ===== */
        .jrpg-lvl-alloc-box {
            background: rgba(139, 107, 74, 0.05);
            border: 1px dashed #8b6b4a;
            border-radius: 6px;
            padding: 10px;
            margin-bottom: 12px;
        }
        .jrpg-lvl-alloc-header {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            font-weight: bold;
            color: #6b2e2e;
            margin-bottom: 8px;
            border-bottom: 1px solid #d2b48c;
            padding-bottom: 4px;
        }
        .jrpg-lvl-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 6px;
            font-size: 13px;
        }
        .jrpg-lvl-controls {
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .jrpg-lvl-val {
            width: 20px;
            text-align: center;
            font-weight: bold;
            color: #8e44ad;
        }

        /* ===== 英灵卡片 ===== */
        .jrpg-spirit-card {
            background: rgba(255, 250, 240, 0.8);
            border: 2px solid #d2b48c;
            border-radius: 6px;
            padding: 12px;
            display: flex;
            gap: 10px;
            align-items: flex-start;
            cursor: pointer;
            touch-action: manipulation;
            transition: all 0.2s;
        }
        .jrpg-spirit-card:hover {
            border-color: #8b6b4a;
            background: rgba(255, 250, 240, 1);
        }
        .jrpg-spirit-card.selected {
            border-color: #6b2e2e;
            background: rgba(107, 46, 46, 0.08);
            box-shadow: 0 0 8px rgba(107, 46, 46, 0.2);
        }
        .jrpg-spirit-quote {
            font-size: 11px;
            margin-top: 4px;
            font-style: italic;
        }

        /* ===== 主线任务 / DLC ===== */
        .jrpg-dlc-badge {
            display: inline-block;
            background: #e67e22;
            color: #fff;
            font-size: 10px;
            font-weight: bold;
            padding: 2px 8px;
            border-radius: 10px;
            margin-left: 6px;
            letter-spacing: 0.5px;
        }
        .jrpg-quest-card {
            background: rgba(255, 250, 240, 0.8);
            border: 1px solid #d2b48c;
            border-radius: 6px;
            padding: 12px 14px;
            margin-bottom: 10px;
            transition: all 0.2s;
        }
        .jrpg-quest-card.dlc {
            border-left: 4px solid #e67e22;
            background: rgba(230, 126, 34, 0.05);
        }
        .jrpg-quest-card .quest-title {
            font-weight: bold;
            color: #6b2e2e;
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .jrpg-quest-card .quest-meta {
            font-size: 11px;
            color: #7f8c8d;
            margin: 4px 0 6px 0;
        }
        .jrpg-quest-card .quest-desc {
            font-size: 13px;
            line-height: 1.5;
            color: #4a3623;
        }
        .jrpg-quest-card .quest-reward {
            font-size: 12px;
            color: #27ae60;
            margin-top: 6px;
            padding-top: 6px;
            border-top: 1px dashed #d2b48c;
        }
        .jrpg-quest-card .quest-progress {
            margin-top: 8px;
            background: rgba(139, 107, 74, 0.12);
            border-radius: 4px;
            padding: 6px 10px;
            font-size: 12px;
            color: #6b4e31;
        }
        .jrpg-quest-card .quest-progress .bar {
            display: inline-block;
            background: #8b6b4a;
            height: 4px;
            border-radius: 2px;
            margin-top: 4px;
            width: 0%;
        }
        .jrpg-quest-card .quest-progress .bar-label {
            float: right;
            font-size: 10px;
            color: #8b6b4a;
        }

        /* ===== 响应式 ===== */
        @media (max-width: 600px) {
            .jrpg-cc-wrapper {
                margin: 0;
                padding: 15px;
                border-radius: 0;
                border: none;
                border-top: 4px double #8b6b4a;
                border-bottom: 4px double #8b6b4a;
            }
            .jrpg-grid-3,
            .jrpg-grid-2,
            .jrpg-grid-4,
            .jrpg-attr-grid,
            .jrpg-kit-box,
            .jrpg-shop-grid,
            .jrpg-npc-grid {
                grid-template-columns: 1fr;
                gap: 10px;
            }
            .jrpg-tabs-nav {
                gap: 2px;
            }
            .jrpg-tab-label {
                padding: 8px 2px;
                font-size: 11px;
            }
            .jrpg-status-bar {
                justify-content: flex-start;
                gap: 8px 15px;
            }
            .jrpg-attr-row {
                padding: 10px;
            }
            .jrpg-shop-item {
                padding: 8px 10px;
            }
            .jrpg-npc-card {
                padding: 12px;
            }
        }

        /* ===== 锁定状态样式 ===== */
        .jrpg-locked {
            opacity: 0.7;
            pointer-events: none;
            background: #e8e0d6 !important;
        }
        .jrpg-locked-select {
            opacity: 0.7;
            pointer-events: none;
            background: #e8e0d6 !important;
        }
        .jrpg-lock-badge {
            display: inline-block;
            background: #8b6b4a;
            color: #f4ebd8;
            font-size: 10px;
            padding: 1px 8px;
            border-radius: 10px;
            margin-left: 6px;
            letter-spacing: 0.3px;
        }

        /* 职业要求提示 */
        .jrpg-req-box {
            margin-bottom: 10px;
            padding: 8px;
            background: rgba(255, 235, 205, 0.8);
            border: 1px solid #d2b48c;
            border-radius: 4px;
            font-size: 12px;
            line-height: 1.5;
        }
        .jrpg-req-ok { color: #27ae60; font-weight: bold; }
        .jrpg-req-fail { color: #e74c3c; font-weight: bold; }
    </style>
</head>
<body>

    <div class="jrpg-cc-wrapper" id="jrpg-cc-panel">

        <!-- ===== 标题 ===== -->
        <div class="jrpg-cc-title">转 生 契 约</div>

        <!-- ===== 状态栏 ===== -->
        <div class="jrpg-status-bar">
            <span>总等级: <span id="disp-lvl" style="color:#8e44ad;">1</span></span>
            <span class="jrpg-hp">HP: <span id="calc-hp">0</span></span>
            <span class="jrpg-mp">MP: <span id="calc-mp">0</span></span>
            <span>技能点: <span id="calc-sp" style="color:#27ae60;">0</span></span>
            <span>资金: <span id="disp-money" style="color:#d35400;">10</span> 银盾</span>
            <span>时期: <span id="disp-era" style="color:#8e44ad;">暗流期</span></span>
        </div>

        <!-- ===== 标签页 Radio ===== -->
        <input type="radio" name="cc-tabs" id="cc-tab1" checked class="jrpg-tab-radio">
        <input type="radio" name="cc-tabs" id="cc-tab2" class="jrpg-tab-radio">
        <input type="radio" name="cc-tabs" id="cc-tab3" class="jrpg-tab-radio">
        <input type="radio" name="cc-tabs" id="cc-tab4" class="jrpg-tab-radio">
        <input type="radio" name="cc-tabs" id="cc-tab5" class="jrpg-tab-radio">
        <input type="radio" name="cc-tabs" id="cc-tab6" class="jrpg-tab-radio">
        <input type="radio" name="cc-tabs" id="cc-tab7" class="jrpg-tab-radio">
        <input type="radio" name="cc-tabs" id="cc-tab8" class="jrpg-tab-radio">

        <!-- ===== 标签页导航 ===== -->
        <div class="jrpg-tabs-nav">
            <label for="cc-tab1" class="jrpg-tab-label">Ⅰ. 起源</label>
            <label for="cc-tab2" class="jrpg-tab-label">Ⅱ. 属性</label>
            <label for="cc-tab3" class="jrpg-tab-label">Ⅲ. 职业</label>
            <label for="cc-tab4" class="jrpg-tab-label">Ⅳ. 加护</label>
            <label for="cc-tab5" class="jrpg-tab-label">Ⅴ. 行囊</label>
            <label for="cc-tab6" class="jrpg-tab-label">Ⅵ. 伙伴</label>
            <label for="cc-tab7" class="jrpg-tab-label">Ⅶ. 英灵</label>
            <label for="cc-tab8" class="jrpg-tab-label" style="background:#e6d5b8;color:#6b2e2e;">Ⅷ. 主线 <span style="font-size:10px;background:#e67e22;color:#fff;padding:1px 6px;border-radius:8px;margin-left:2px;">DLC</span></label>
        </div>

        <!-- ===== 标签页内容 ===== -->
        <div class="jrpg-tabs-content">

            <!-- ====== 第1页：起源 ====== -->
            <div id="content1" class="jrpg-tab-panel">
                <div class="jrpg-grid-3">
                    <div>
                        <label class="jrpg-cc-label">角色姓名</label>
                        <input type="text" class="jrpg-cc-input" id="cc-name" placeholder="你的名字...">
                    </div>
                    <div>
                        <label class="jrpg-cc-label">性别</label>
                        <select class="jrpg-cc-select" id="cc-gender">
                            <option value="男">男</option>
                            <option value="女">女</option>
                            <option value="不明">不明</option>
                        </select>
                    </div>
                    <div>
                        <label class="jrpg-cc-label">年龄</label>
                        <input type="number" class="jrpg-cc-input" id="cc-age" min="0" max="9999" value="17" placeholder="17">
                    </div>
                </div>

                <div class="jrpg-grid-2">
                    <div>
                        <label class="jrpg-cc-label">种族血脉 <span id="race-lock-badge" style="display:none;" class="jrpg-lock-badge">已锁定</span></label>
                        <select class="jrpg-cc-select" id="cc-race" onchange="updateRaceBonus()">
                            <option value="" disabled selected>-- 选择种族 --</option>
                            <option value="人类" data-bonus='{"str":1,"dex":1}'>人类 (力+1 敏+1)</option>
                            <option value="精灵" data-bonus='{"dex":2,"int":1}'>精灵 (敏+2 智+1)</option>
                            <option value="矮人" data-bonus='{"con":2,"str":1}'>矮人 (体+2 力+1)</option>
                            <option value="兽人" data-bonus='{"str":2,"con":1}'>兽人 (力+2 体+1)</option>
                            <option value="翼民" data-bonus='{"dex":2,"wis":1}'>翼民 (敏+2 感+1)</option>
                            <option value="海妖" data-bonus='{"int":2,"cha":1}'>海妖 (智+2 魅+1)</option>
                            <option value="龙裔" data-bonus='{"con":2,"str":1}'>龙裔 (体+2 力+1)</option>
                            <option value="半身人" data-bonus='{"dex":2,"cha":1}'>半身人 (敏+2 魅+1)</option>
                            <option value="地精" data-bonus='{"dex":2}'>地精 (敏+2)</option>
                            <option value="血族" data-bonus='{"dex":2,"cha":1}'>血族 (敏+2 魅+1)</option>
                            <option value="蜥蜴种" data-bonus='{"str":2,"con":1}'>蜥蜴种 (力+2 体+1)</option>
                            <option value="鱼人" data-bonus='{"con":2}'>鱼人 (体+2)</option>
                            <!-- 大炎龙朝种族（由DLC控制） -->
                        </select>
                    </div>
                    <div>
                        <label class="jrpg-cc-label">总等级 (上限20级) <span id="level-lock-badge" style="display:none;" class="jrpg-lock-badge">已锁定</span></label>
                        <input type="number" class="jrpg-cc-input" id="cc-level" min="1" max="20" value="1" onchange="onLevelChange()">
                    </div>
                </div>

                <label class="jrpg-cc-label">身份背景</label>
                <select class="jrpg-cc-select" id="cc-identity-preset" onchange="applyPreset(this.value)">
                    <option value="" disabled selected>-- 翻阅命运之书 --</option>
                    <option value="保留前世记忆，在这个世界作为一个毫无防备的婴儿重新出生，一切从零开始。">👶 从零转生 — 重活一世的无知新生</option>
                    <option value="时钟塔激进派的叛逃研究员，因窃取禁忌研究资料而被执行部通缉。">🔬 时钟塔叛逃研究员 — 被追猎的知识窃贼</option>
                    <option value="阿尔比恩异端审判庭的头号猎物，被扣上莫须有的渎神罪名逃亡至今。">⛓️ 异端审判庭逃犯 — 圣光之下的猎物</option>
                    <option value="莫尔加纳铁锚营前哨站的唯一生还者，那夜发生的事至今不愿回忆。">🌑 莫尔加纳唯一生还者 — 深渊归来的沉默者</option>
                    <option value="卡兰蒂亚红狮商会的前合伙人，因一笔失败的遗迹投资血本无归沦为冒险者。">💰 商会破产合伙人 — 一夜赤贫的投机者</option>
                    <option value="帝国魔导兵团服役十年的退役老兵，退伍金被旧战友卷走，身无分文。">🛡️ 帝国退役老兵 — 被遗忘的钢刃</option>
                    <option value="涅瑞廷深海矿场逃出的鱼人/海妖奴隶，陆地上的一切都是陌生的。">🌊 深海叛逃奴隶 — 挣脱镣铐的异族</option>
                    <option value="乌尔坎新大陆远征军的逃兵，目睹了帝国对蜥蜴种部落的屠杀后逃离。">🏴 远征军逃兵 — 染血的逃亡者</option>
                    <option value="阿尔比恩边境的落魄贵族子弟，因得罪大主教被家族除名流放。">👑 被流放的落魄贵族 — 失冕的孤狼</option>
                    <option value="什么都不记得的流浪者，醒来时身处陌生的城镇，身上只有一把旧剑和空白的记忆。">🌫️ 失忆的流浪者 — 空白之书的旅人</option>
                    <option value="在王宫被召唤出来的异界勇者，作为改变世界的变数而存在">🌟 异界勇者 — 被选中的变革者</option>                       
 <option value="__GOBLIN__">🐗 转生为哥布林</option>
<option value="__PRIEST__">✝️ 神官见习 — 初披白袍的见习祭司</option>

<option value="__WITCH_APPRENTICE__">🧙 魔女学徒 — 被魔女所救的孤童</option>


<option value="__KNIGHT__">⚔️ 继承爵位 — 年轻领主的沉重冠冕</option>

                      <option value="__TRANSMIGRATION__">🌌 异世界穿越的变局</option>
                      <option value="__MUSHROOM__">🍄 偶遇传说蘑菇人——D级冒险者的奇遇</option>
                    <!-- ===== 咩咩大陆开局 ===== -->
                    <option value="__MEIMEI_1__">🐑 白云头冠王国的逃亡羊</option>
                    <option value="__MEIMEI_2__">🐑 软草甸王国的流浪商人</option>
                    <option value="__DAYAN__">🔥 大炎龙朝·龙裔遗孤</option>
                </select>
                <textarea class="jrpg-cc-textarea" id="cc-identity" placeholder="在此详细描述你的身份背景。可以完全自定义，写你想写的任何内容..."></textarea>

                <label class="jrpg-cc-label">灵魂信仰</label>
                <select class="jrpg-cc-select" id="cc-faith" onchange="checkFaithAndRace()">
                    <option value="无信仰">无信仰 / 仅敬畏本源意志</option>
                    <optgroup label="人类主神">
                        <option value="圣光神·索利昂">圣光神·索利昂 (秩序与驱邪)</option>
                        <option value="战争之主·巴尔迦斯">战争之主·巴尔迦斯 (战争与勇气)</option>
                        <option value="海潮母神·玛瑞尔">海潮母神·玛瑞尔 (航海与丰渔)</option>
                    </optgroup>
                    <optgroup label="亚人诸神">
                        <option value="星辉之树·艾尔洛维安">星辉之树·艾尔洛维安 (精灵·生命密林)</option>
                        <option value="炉心父神·多恩">炉心父神·多恩 (矮人·锻造匠艺)</option>
                        <option value="苍狼大父·库图拉">苍狼大父·库图拉 (兽人·力量狩猎)</option>
                        <option value="风灵·希尔菲德">风灵·希尔菲德 (翼民·风与天空)</option>
                        <option value="深渊之潮·涅柔斯">深渊之潮·涅柔斯 (海妖·深海压制)</option>
                        <option value="冰祖·科里维坦">冰祖·科里维坦 (龙裔·寒冰龙血)</option>
                    </optgroup>
                    <optgroup label="新大陆诸神">
                        <option value="大蛇母·希索拉">大蛇母·希索拉 (蜥蜴种·蜕变)</option>
                        <option value="沼牙·克洛索克">沼牙·克洛索克 (蜥蜴种·伏击)</option>
                        <option value="大地父·奥姆巴拉">大地父·奥姆巴拉 (原始人类·根基)</option>
                        <option value="赤日猎主·恩达卡">赤日猎主·恩达卡 (原始人类·烈日)</option>
                    </optgroup>
                    <optgroup label="弱神">
                        <option value="灶火小神·波比">灶火小神·波比 (半身人·家宅)</option>
                        <option value="洞穴之母·格莉奇">洞穴之母·格莉奇 (地精·躲藏)</option>
                        <option value="暗月·诺克提亚">暗月·诺克提亚 (血族·黑夜)</option>
                        <option value="泡沫王·布鲁普">泡沫王·布鲁普 (鱼人·庇护)</option>
                    <optgroup label="图腾诸神（兽人限定）">
                        <option value="巨狼灵·加尔姆" data-desc="库图拉长子，追踪、耐力与持久战之神。灰蓝色冷焰附着四肢与武器，伴随低沉狼嗥回音。">巨狼灵·加尔姆 (狼族·追踪与冷焰)</option>
                        <option value="铁角灵·巴尔古夫" data-desc="防御、坚守与复仇之神。黑铁色光芒从地面或武器渗出，无坚不摧的铁角。">铁角灵·巴尔古夫 (牛族·防御与坚守)</option>
                        <option value="巨熊灵·乌尔萨" data-desc="冬眠、治愈与保护幼崽之神。陈旧琥珀色光芒伴随干燥泥土气息，熊族的沉默守护者。">巨熊灵·乌尔萨 (熊族·治愈与守护)</option>
                        <option value="裂风灵·瑟尔温" data-desc="侦查、预警与信息传递之神。淡蓝色半透明气流从瞳孔和指尖溢出，库图拉的斥候。">裂风灵·瑟尔温 (鹰族·侦查与风讯)</option>
                        <option value="暗鳞灵·希索拉" data-desc="毒、暗杀与秘密守护之神。幽绿色菌丝状光芒在指尖蔓延，汗国不被承认的第五支柱。">暗鳞灵·希索拉 (蛇族·毒与暗杀)</option>
                        <option value="泥牙灵·格罗什" data-desc="农耕、后勤与生存韧性之神。湿润灰褐色光芒从土地渗出，汗国的粮仓守护者。">泥牙灵·格罗什 (猪族·农耕与后勤)</option>
                    <optgroup label="大炎龙朝诸神" id="dayan-faith-group" style="display:none;">
                        <option value="炎祖·瓦尔格里姆" data-desc="大炎龙朝唯一的国教信仰，由真龙残魂被信仰凝聚后升格为神格的特殊存在。掌管龙炎、支配与血脉，通过龙脉系统持续干涉物质世界。">炎祖·瓦尔格里姆 (龙炎/支配/血脉)</option>
                    </optgroup>
                </select>

                <label class="jrpg-cc-label" style="margin-top:15px;">降临地点 <span style="font-weight:normal;color:#7f8c8d;">(世界区域)</span> <span id="loc-lock-badge" style="display:none;" class="jrpg-lock-badge">已锁定</span></label>
                <select class="jrpg-cc-select" id="cc-location" onchange="checkLocationAndClass()">
                    <option value="" disabled selected>-- 命运的投掷 --</option>
                    <optgroup label="奥尔德南帝国">
                        <option value="奥尔德南帝国·艾森格拉德">帝都·艾森格拉德 (中枢/铁冠宫)</option>
                        <option value="奥尔德南帝国·瓦尔海姆">瓦尔海姆 (魔导工业城)</option>
                        <option value="奥尔德南帝国·格伦茨堡">格伦茨堡 (东部边境要塞)</option>
                        <option value="奥尔德南帝国·克洛恩港">克洛恩港 (大型军港)</option>
                        <option value="奥尔德南帝国·布伦纳">布伦纳 (帝国粮仓)</option>
                        <option value="奥尔德南帝国·铃兰镇">铃兰镇 (官道中段/低阶起点)</option>
                        <option value="奥尔德南帝国·黑松镇">黑松镇 (北路商会驻点)</option>
                    </optgroup>
                    <optgroup label="阿尔比恩王国">
                        <option value="阿尔比恩王国·坎特伯里">王都·坎特伯里 (王室/教皇领圣都)</option>
                        <option value="阿尔比恩王国·格洛斯特">格洛斯特 (西境公爵领)</option>
                        <option value="阿尔比恩王国·林登">林登 (商业城镇/城邦渗透)</option>
                        <option value="阿尔比恩王国·白崖">白崖 (圣光神学院/异端审判庭)</option>
                        <option value="阿尔比恩王国·哈沃德">哈沃德 (贫穷北境)</option>
                        <option value="阿尔比恩王国·蔷薇镇">蔷薇镇 (王国乡间)</option>
                        <option value="阿尔比恩王国·雾谷村">雾谷村 (西部山区/神秘影子)</option>
                        <option value="阿尔比恩王国·石桥镇">石桥镇 (边境小镇)</option>
                        <option value="阿尔比恩王国·灰鸥港">灰鸥港 (沿海渔港)</option>
                    </optgroup>
                    <optgroup label="卡兰蒂亚合众城邦">
                        <option value="卡兰蒂亚·梅萨利亚">梅萨利亚港 (商议会/冒险者公会总部)</option>
                        <option value="卡兰蒂亚·阿尔卡纳">塔城·阿尔卡纳 (时钟塔所在地)</option>
                        <option value="卡兰蒂亚·费里亚">费里亚 (造船中心)</option>
                        <option value="卡兰蒂亚·诺瓦港">诺瓦港 (新大陆出发港)</option>
                        <option value="卡兰蒂亚·奥里安">奥里安 (金融中心/最大银行)</option>
                        <option value="卡兰蒂亚·巴扎">巴扎 (陆路交界贸易镇)</option>
                    </optgroup>
                    <optgroup label="多尔海姆 (矮人)">
                        <option value="多尔海姆·铁门镇">铁门镇 (矮人贸易门户/外族聚集)</option>
                        <option value="多尔海姆·碎石镇">碎石镇 (矮人外向聚居地/工匠维修)</option>
                        <option value="多尔海姆·铁心城">铁心城 (首都/天然溶洞群/限矮人)</option>
                        <option value="多尔海姆·大锻炉">大锻炉 (政治核心/永燃巨炉/限矮人)</option>
                        <option value="多尔海姆·酿造谷">酿造谷 (烈酒产地/限矮人)</option>
                    </optgroup>
                    <optgroup label="乌尔加特汗国 (兽人)">
                        <option value="乌尔加特汗国·风牙镇">风牙镇 (对外贸易镇/战马拍卖)</option>
                        <option value="乌尔加特汗国·大汗牙帐">大汗牙帐·乌尔加特 (政治中枢/移动营地)</option>
                        <option value="乌尔加特汗国·鹰巢镇">鹰巢镇 (鹰族立体城镇/崖壁高地)</option>
                        <option value="乌尔加特汗国·铁角城">铁角城 (牛族重镇/唯一城墙据点)</option>
                        <option value="乌尔加特汗国·熊脊林营">熊脊林营 (熊族基地/狂战士训练)</option>
                        <option value="乌尔加特汗国·猪河镇">猪河镇 (猪族农耕区/后勤中枢)</option>
                        <option value="乌尔加特汗国·蛇穴">蛇穴·无名 (蛇族地下毒物研究所)</option>
                        <option value="乌尔加特汗国·狼牙关">狼牙关 (东南部前线要隘)</option>
                    </optgroup>
                    <optgroup label="涅瑞廷 (海妖)">
                        <option value="涅瑞廷·潮汐岛">潮汐岛·莫尔纳斯 (唯一地上接待/贸易点)</option>
                        <option value="涅瑞廷·珊瑚市">珊瑚市 (浅海平民区/对外贸易/限潜水装备)</option>
                        <option value="涅瑞廷·浅潮镇">浅潮镇 (领海边境哨镇/底层驻地)</option>
                        <option value="涅瑞廷·暖流村">暖流村 (浅层孵化区/防卫严密)</option>
                    </optgroup>
                    <optgroup label="尼弗海姆 (龙裔)">
                        <option value="尼弗海姆·寒铁镇">寒铁镇 (南缘矿工镇/唯一贸易点)</option>
                        <option value="尼弗海姆·猎火镇">猎火镇 (猎团集结镇/南缘起点)</option>
                        <option value="尼弗海姆·极光村">极光村 (冻土冰原/长毛牛放牧)</option>
                        <option value="尼弗海姆·霜牙城">霜牙城 (首都/龙王居所/限极寒抗性)</option>
                        <option value="尼弗海姆·祖灵冰原">祖灵冰原 (最高圣地/龙骨葬/极寒死地)</option>
                    </optgroup>
                    <optgroup label="艾瑟尔邦联 (翼民)">
                        <option value="艾瑟尔邦联·风港镇">风港镇 (地面接驳点/山巅起降台)</option>
                        <option value="艾瑟尔邦联·风港台地">风港台地 (地面最大贸易据点/奴隶市场)</option>
                        <option value="艾瑟尔邦联·云下市集">云下市集 (山脚贸易镇)</option>
                        <option value="艾瑟尔邦联·瑟拉艾洛">瑟拉艾洛 (最大主岛首都/限飞行或空运)</option>
                    </optgroup>
                    <optgroup label="希尔凡蒂尔 (精灵)">
                        <option value="希尔凡蒂尔·晨露台地">晨露台地 (唯一对外接待地点/需通行许可)</option>
                        <option value="希尔凡蒂尔·外围林地">外围林地 (封闭王廷边缘)</option>
                        <option value="希尔凡蒂尔·灰腐林">灰腐林 (半精灵流放地/结界边缘毒瘴)</option>
                        <option value="希尔凡蒂尔·星辉王廷">星辉王廷 (精灵首都/限精灵种族)</option>
                        <option value="希尔凡蒂尔·银叶湖畔">银叶湖畔 (中环最大平民聚落)</option>
                    </optgroup>
                    <optgroup label="莫尔加纳 (魔潮区域)">
                        <option value="莫尔加纳·铁锚营">铁锚营 (潮息带最大前哨)</option>
                        <option value="莫尔加纳·帝国第七站">帝国第七站 (官方采掘设施/戒备森严)</option>
                        <option value="莫尔加纳·蚀骨域边缘">蚀骨域边缘 (高危遗迹区)</option>
                    </optgroup>
                    <optgroup label="乌尔坎 (新大陆)">
                        <option value="乌尔坎·新梅萨利亚">新梅萨利亚 (城邦最大殖民港)</option>
                        <option value="乌尔坎·帝国堡">帝国堡 (远征军要塞)</option>
                        <option value="乌尔坎·潮汐村">潮汐村 (蜥蜴种沿海部落)</option>
                        <option value="乌尔坎·泥心城">泥心城 (内陆原始人类都城/暂无殖民者)</option>
                        <option value="乌尔坎·赤岩城">赤岩城·烈日王座 (红土高原立体城市/狂热信仰)</option>
                        <option value="乌尔坎·沉木城">沉木城 (南部沼泽巨木隐秘聚落/环境恶劣)</option>
                    </optgroup>
                    <!-- 大炎龙朝地区（由DLC控制） -->
                </select>
            </div>

            <!-- ====== 第2页：属性 ====== -->
            <div id="content2" class="jrpg-tab-panel">
                <div style="display:flex; justify-content:space-between; margin-bottom:10px;">
                    <label class="jrpg-cc-label" style="margin:0;">严格专精购点制 (基础值8起始) — 总点: <span id="cc-max-points" style="color:#8e44ad;">20</span></label>
                    <span style="font-size:14px; font-weight:bold;">剩余: <span id="cc-points" style="color:#c0392b;">20</span> 点</span>
                </div>
                <div class="jrpg-attr-grid">
                    <div class="jrpg-attr-row">
                        <span class="jrpg-attr-name">力量</span>
                        <div class="jrpg-attr-controls"><button class="jrpg-btn-sm" onclick="changeAttr('str',-1)">−</button><span class="jrpg-attr-base" id="base-str">8</span><button class="jrpg-btn-sm" onclick="changeAttr('str',1)">+</button></div>
                        <span class="jrpg-attr-bonus" id="bonus-str"></span><span class="jrpg-attr-final" id="final-str">8</span>
                    </div>
                    <div class="jrpg-attr-row">
                        <span class="jrpg-attr-name">敏捷</span>
                        <div class="jrpg-attr-controls"><button class="jrpg-btn-sm" onclick="changeAttr('dex',-1)">−</button><span class="jrpg-attr-base" id="base-dex">8</span><button class="jrpg-btn-sm" onclick="changeAttr('dex',1)">+</button></div>
                        <span class="jrpg-attr-bonus" id="bonus-dex"></span><span class="jrpg-attr-final" id="final-dex">8</span>
                    </div>
                    <div class="jrpg-attr-row">
                        <span class="jrpg-attr-name">体质</span>
                        <div class="jrpg-attr-controls"><button class="jrpg-btn-sm" onclick="changeAttr('con',-1)">−</button><span class="jrpg-attr-base" id="base-con">8</span><button class="jrpg-btn-sm" onclick="changeAttr('con',1)">+</button></div>
                        <span class="jrpg-attr-bonus" id="bonus-con"></span><span class="jrpg-attr-final" id="final-con">8</span>
                    </div>
                    <div class="jrpg-attr-row">
                        <span class="jrpg-attr-name">智力</span>
                        <div class="jrpg-attr-controls"><button class="jrpg-btn-sm" onclick="changeAttr('int',-1)">−</button><span class="jrpg-attr-base" id="base-int">8</span><button class="jrpg-btn-sm" onclick="changeAttr('int',1)">+</button></div>
                        <span class="jrpg-attr-bonus" id="bonus-int"></span><span class="jrpg-attr-final" id="final-int">8</span>
                    </div>
                    <div class="jrpg-attr-row">
                        <span class="jrpg-attr-name">感知</span>
                        <div class="jrpg-attr-controls"><button class="jrpg-btn-sm" onclick="changeAttr('wis',-1)">−</button><span class="jrpg-attr-base" id="base-wis">8</span><button class="jrpg-btn-sm" onclick="changeAttr('wis',1)">+</button></div>
                        <span class="jrpg-attr-bonus" id="bonus-wis"></span><span class="jrpg-attr-final" id="final-wis">8</span>
                    </div>
                    <div class="jrpg-attr-row">
                        <span class="jrpg-attr-name">魅力</span>
                        <div class="jrpg-attr-controls"><button class="jrpg-btn-sm" onclick="changeAttr('cha',-1)">−</button><span class="jrpg-attr-base" id="base-cha">8</span><button class="jrpg-btn-sm" onclick="changeAttr('cha',1)">+</button></div>
                        <span class="jrpg-attr-bonus" id="bonus-cha"></span><span class="jrpg-attr-final" id="final-cha">8</span>
                    </div>
                </div>
                <div style="font-size: 11px; color: #7f8c8d; margin-top: 10px; text-align: center; line-height: 1.4;">
                    费用：8→13每点花1购点；13→14花2购点；14→15花2购点。<br>
                    种族加值在最终值中显示（绿色数字），不消耗购点。<br>
                    总购点随等级增长：Lv1=20点，每升1级+1点，上限27点。<br>等级变动将重置属性分配。
                </div>
            </div>

            <!-- ====== 第3页：职业 ====== -->
            <div id="content3" class="jrpg-tab-panel">
                <label class="jrpg-cc-label">主修职业 <span style="font-weight:normal;color:#7f8c8d;">(决定基础HP/MP/SP算法)</span> <span id="class-lock-badge" style="display:none;" class="jrpg-lock-badge">已锁定</span></label>
                <select class="jrpg-cc-select" id="cc-class" onchange="checkLocationAndClass()">
                    <option value="" disabled selected>-- 选择主职业 --</option>
                    <!-- 新增：无职业 -->
                    <option value="无职业" data-hp="6" data-sp="0" data-mp="0">无职业 (HP骰D6，无SP/MP)</option>
                    <optgroup label="武技系">
                        <option value="战士" data-hp="10" data-sp="4" data-spdice="6" data-mp="0">战士 (近战输出 / 武器精通)</option>
                        <option value="骑士" data-hp="10" data-sp="3" data-mp="0">骑士 (重装坦克 / 光环守护)</option>
                        <option value="猎人" data-hp="8" data-sp="4" data-spdice="4" data-mp="0">猎人 (远程物理 / 陷阱追踪)</option>
                        <option value="斥候" data-hp="8" data-sp="5" data-spdice="4" data-mp="0">斥候 (潜行暗杀 / 情报侦查)</option>
                        <option value="狂战士" data-hp="12" data-sp="3" data-spdice="8" data-mp="0">狂战士 (爆发物理 / 浴血死战)</option>
                    </optgroup>
                    <optgroup label="魔法系">
                        <option value="元素法师" data-hp="6" data-sp="5" data-mpdice="6" data-mp="int">元素法师 (范围法伤 / 元素掌控)</option>
                        <option value="符文师" data-hp="6" data-sp="5" data-mpdice="6" data-mp="int">符文师 (装备附魔 / 结界阵列)</option>
                        <option value="塑能师" data-hp="6" data-sp="5" data-mpdice="8" data-mp="int">塑能师 (纯粹爆破 / 力场构装)</option>
                        <option value="死灵法师" data-hp="6" data-sp="4" data-mpdice="6" data-mp="int">死灵法师 (亡灵操控 / 诅咒削弱)</option>
                        <option value="召唤师" data-hp="6" data-sp="5" data-mpdice="6" data-mp="int">召唤师 (异界契约 / 空间干涉)</option>
                        <option value="圣光法师" data-hp="6" data-sp="4" data-mpdice="6" data-mp="int">圣光法师 (法术治愈 / 圣光驱邪)</option>
                        <option value="德鲁伊" data-hp="8" data-sp="3" data-mpdice="6" data-mp="int">德鲁伊 (自然变形 / 毒素治愈)</option>
                    </optgroup>
                    <optgroup label="神术系">
                        <option value="神官" data-hp="8" data-sp="4" data-mpdice="6" data-mp="wis">神官 (信仰治愈 / 神明奇迹)</option>
                        <option value="圣殿骑士" data-hp="8" data-sp="3" data-mpdice="4" data-mp="wis">圣殿骑士 (信仰物攻 / 圣光审判)</option>
                    </optgroup>
                    <optgroup label="混合系">
                        <option value="魔剑士" data-hp="8" data-sp="4" data-mpdice="4" data-mp="int">魔剑士 (魔武双修 / 元素斩击)</option>
                        <option value="药剂师" data-hp="6" data-sp="5" data-mp="0">药剂师 (道具辅助 / 剧毒调配)</option>
                        <option value="魔导技师" data-hp="6" data-sp="5" data-mpdice="6" data-mp="int">魔导技师 (构装操控 / 魔导火力)</option>
                    </optgroup>
                    <optgroup label="乌尔坎特有 (蛮荒与野性)">
                        <option value="祭司" data-hp="8" data-sp="0" data-mp="wis">祭司 (蛮荒神术 / 仪式降力)</option>
                        <option value="战士(乌尔坎)" data-hp="10" data-sp="3" data-mp="0">战士[乌尔坎] (丛林战 / 投掷精通)</option>
                        <option value="狂战士(乌尔坎)" data-hp="12" data-sp="3" data-mp="0">狂战士[乌尔坎] (血祭图腾 / 原始死斗)</option>
                        <option value="猎手(乌尔坎)" data-hp="8" data-sp="4" data-mp="0">猎手[乌尔坎] (毒箭陷阱 / 巨蜥协同)</option>
                    </optgroup>
                    <!-- 大炎龙朝职业（由DLC控制） -->
                </select>

                <div class="jrpg-grid-2">
                    <div>
                        <label class="jrpg-cc-label">兼职 1 <span style="font-weight:normal;color:#7f8c8d;">(选填)</span></label>
                        <select class="jrpg-cc-select" id="cc-subclass1" onchange="checkLocationAndClass()">
                            <option value="">-- 无兼职 --</option>
                            <option value="战士">战士</option><option value="骑士">骑士</option><option value="猎人">猎人</option><option value="斥候">斥候</option><option value="狂战士">狂战士</option>
                            <option value="元素法师">元素法师</option><option value="符文师">符文师</option><option value="塑能师">塑能师</option><option value="死灵法师">死灵法师</option><option value="召唤师">召唤师</option><option value="圣光法师">圣光法师</option>
                            <option value="神官">神官</option><option value="圣殿骑士">圣殿骑士</option>
                            <option value="魔剑士">魔剑士</option><option value="药剂师">药剂师</option><option value="魔导技师">魔导技师</option>
                            <option value="德鲁伊">德鲁伊</option>
                            <option value="祭司">祭司[乌尔坎]</option><option value="战士(乌尔坎)">战士[乌尔坎]</option><option value="狂战士(乌尔坎)">狂战士[乌尔坎]</option><option value="猎手(乌尔坎)">猎手[乌尔坎]</option>
                            <!-- 大炎职业兼职选项动态添加 -->
                        </select>
                    </div>
                    <div>
                        <label class="jrpg-cc-label">兼职 2 <span style="font-weight:normal;color:#7f8c8d;">(选填)</span></label>
                        <select class="jrpg-cc-select" id="cc-subclass2" onchange="checkLocationAndClass()">
                            <option value="">-- 无兼职 --</option>
                            <option value="战士">战士</option><option value="骑士">骑士</option><option value="猎人">猎人</option><option value="斥候">斥候</option><option value="狂战士">狂战士</option>
                            <option value="元素法师">元素法师</option><option value="符文师">符文师</option><option value="塑能师">塑能师</option><option value="死灵法师">死灵法师</option><option value="召唤师">召唤师</option><option value="圣光法师">圣光法师</option>
                            <option value="神官">神官</option><option value="圣殿骑士">圣殿骑士</option>
                            <option value="魔剑士">魔剑士</option><option value="药剂师">药剂师</option><option value="魔导技师">魔导技师</option>
                            <option value="德鲁伊">德鲁伊</option>
                            <option value="祭司">祭司[乌尔坎]</option><option value="战士(乌尔坎)">战士[乌尔坎]</option><option value="狂战士(乌尔坎)">狂战士[乌尔坎]</option><option value="猎手(乌尔坎)">猎手[乌尔坎]</option>
                        </select>
                    </div>
                </div>

                <div class="jrpg-lvl-alloc-box" id="job-allocator-box" style="display:none;">
                    <div class="jrpg-lvl-alloc-header">
                        <span>分配职业等级 (总等级: <span id="alloc-total-lvl">1</span>)</span>
                        <span style="color:#c0392b;">待分配: <span id="alloc-remain-lvl">0</span></span>
                    </div>
                    <div id="alloc-rows"></div>
                </div>

                <!-- 职业要求与属性状态显示 -->
                <div id="job-requirements-display" style="display:none;" class="jrpg-req-box">
                    <span id="job-req-text"></span>
                </div>

                <label class="jrpg-cc-label">技能树 <span style="font-weight:normal;color:#7f8c8d;">(根据该职业分配的等级解锁)</span></label>
                <div class="jrpg-skill-tree" id="skill-tree">
                    <div style="text-align:center; color:#aaa; margin-top:10px;">请先选择职业</div>
                </div>

                <label class="jrpg-cc-label" style="margin-top:12px;">自定义额外技能 <span style="font-weight:normal;color:#7f8c8d;">(不消耗点数)</span></label>
                <input type="text" class="jrpg-cc-input" id="cc-custom-skills" placeholder="例: 异界语言通晓, 野外求生经验">
            </div>

            <!-- ====== 第4页：加护 ====== -->
            <div id="content4" class="jrpg-tab-panel">
                <label class="jrpg-cc-label">本源加护 <span id="bless-lock-badge" style="display:none;" class="jrpg-lock-badge">已锁定</span></label>
                <select class="jrpg-cc-select" id="cc-blessing-type" onchange="updateBlessingDetail()">
                    <option value="无" data-desc="无任何额外加成。以纯粹凡人之躯踏入世界。">无加护 (凡人之躯)</option>
                    <optgroup label="唯一加护">
                        <option value="死亡回溯" data-desc="效果：被动回溯，本源意志给予的馈赠，死亡后会自动倒流时间至上一个安全节点。每次回溯都可能带来未知的代价或对世界线的轻微干扰。无法主动触发，无法控制回溯的时间距离。">死亡回溯 (唯一命运)</option>
                    </optgroup>
                    <optgroup label="传说命格 (同时代仅一人·本源意志直接刻印)">
                        <option value="贤者命格" data-desc="效果：所有魔法系技能MP消耗减半(最低1)；施法检定永久+3；可同时修习三个魔法学派而无惩罚；魔力回路品质视为最高等级，MP上限+50%；精英级以下术式无需咏唱直接瞬发；每日1次可将任一己方施法效果翻倍(贤者权能·极光)。代价：承载过量魔力导致肉体脆弱——HP上限永久-20%，体质检定永久劣化。">贤者命格 (魔法至高·本源刻印)</option>
                        <option value="魔女命格" data-desc="效果：完全无视六大学派分类限制，可自由组合任意术式碎片创造全新魔法；施法永远无需咏唱和媒介；所有魔法伤害与效果+100%；可感知半径100尺内一切魔力流动并解析其结构；每日1次可复制本战斗中目击过的任何魔法并立即以200%威力施放(魔女权能·镜像)。代价：无法使用任何神术和圣光系魔法；被圣光系术法命中时伤害+50%；圣光教会势力初始敌对并通缉。">魔女命格 (异端之力·本源刻印)</option>
                        <option value="勇者命格" data-desc="效果：所有物理攻击检定+3；HP每级额外+8；暴击判定范围扩大至18-20；对魔兽类敌人伤害额外+2d6；武技系SP消耗减半(最低1)；每日1次HP归零时自动恢复至50%最大HP并获得1轮完全无敌+额外完整回合(勇者权能·不屈)。代价：本源意志的试炼——每次升级后强制触发一次与等级+2敌人的单独战斗事件，败北则失去本次升级获得的属性点。">勇者命格 (战力极限·本源刻印)</option>
                        <option value="神龙命格" data-desc="效果：获得完整冰息龙息能力(5d8冰伤，短休恢复2次使用)；寒冷伤害完全免疫且火焰伤害抗性(减半)；力量与体质永久+3；可进入完全半龙化形态(全属性+4，获得飞行60尺，天生护甲+4，持续5轮，短休恢复1次)；30尺龙威气场——敌人首次进入需意志豁免DC18否则恐惧1轮且攻击劣化(神龙权能·霜威)。代价：仅龙裔可选；半龙化形态下身份必然暴露无法隐藏；人类聚居地中社交检定永久-2；半龙化结束后24小时内炎热环境全属性检定劣化。">神龙命格 (龙族至尊·本源刻印) ※仅龙裔</option>
                    </optgroup>
                    <optgroup label="恩赐级加护">
                        <option value="剑术的恩赐" data-desc="效果：近战武器攻击检定+1；武技系主动技能SP消耗-1(最低1)；每日首次近战暴击时额外+2d6伤害。">剑术的恩赐 (近战强化)</option>
                        <option value="魔力亲和的恩赐" data-desc="效果：MP上限+20%(向上取整)；魔力感知自动成功无需掷骰；习得新魔法所需时间减半。">魔力亲和的恩赐 (施法潜力)</option>
                        <option value="命运的硬币" data-desc="效果：每日1次，任意检定(攻击/豁免/技能)失败后可立即重投，取两次中较高值。该次重投不可再被重投。">命运的硬币 (厄运重投)</option>
                        <option value="探求者之眼" data-desc="效果：察觉/调查检定+2；首次面对任何敌人时自动获知其一项弱点(抗性最低属性或致命弱点)；不会被幻术和伪装欺骗(对应检定优势)。">探求者之眼 (洞察弱点)</option>
                    </optgroup>
                    <optgroup label="回响级加护">
                        <option value="剑术的回响" data-desc="效果：近战武器攻击检定+1。">剑术的回响</option>
                        <option value="弓术的回响" data-desc="效果：远程武器攻击检定+1。">弓术的回响</option>
                        <option value="魔力的回响" data-desc="效果：MP上限+10%(向上取整)。">魔力的回响</option>
                        <option value="信仰的回响" data-desc="效果：神术施展时恢复效果+2。">信仰的回响</option>
                        <option value="生命的回响" data-desc="效果：HP上限+10%(向上取整)。">生命的回响</option>
                        <option value="幸运的回响" data-desc="效果：每日1次，可将自然1的结果改为自然2(避免大失败，但仍可能未命中)。">幸运的回响</option>
                    </optgroup>
                    <optgroup label="神授级加护（世界意志的直接介入）">
                        <option value="铁壁的神授" data-desc="效果：防御值+4；每场战斗1次，可为一名相邻友方抵挡一次致命伤害（将该次伤害全额转移至自身，减免50%）。代价：若被保护的友方在战斗中死亡，该加护永久消失。">铁壁的神授 (战斗·守护)</option>
                        <option value="元素的神授" data-desc="效果：所有元素系魔法伤害+25%；施法时获得30尺内魔力感知，可自动分辨敌方术式的属性与大致强度。代价：自身被对应元素攻击时伤害+30%（元素克制的双刃剑）。">元素的神授 (魔法·掌控)</option>
                        <option value="森林的神授" data-desc="效果：可与所有动植物进行有效交流，获得它们的视野与记忆片段；森林/密林中潜行与生存检定优势。代价：在非自然环境（城市、地牢、遗迹）中，加护效果消失，且感知-2。">森林的神授 (自然·共生)</option>
                        <option value="命运的神授" data-desc="效果：每日3次，任意检定（攻击/豁免/技能）失败后可立即重投，取较高值；可作用于30尺内一名友方。代价：每次使用后，下一次敌方的攻击检定获得+2加值（命运守恒）。">命运的神授 (命运·因果)</option>
                        <option value="生命的神授" data-desc="效果：自身HP上限+30%；短休恢复量翻倍；每场战斗1次，可将一次致死伤害转化为1点HP锁血（伤害清零后保留1HP）。代价：无法被任何形式的"复活"或"回溯"效果影响（死亡回溯除外）。">生命的神授 (生命·延续)</option>
                        <option value="渡鸦的神授" data-desc="效果：每座城市/城镇可标记1个"安全屋"，在任何位置可立即传送回该安全屋（每日1次）；可短暂看到死者生前的最后一幕。代价：每次使用传送后，未来12小时内HP上限临时-10%（不可叠加）。">渡鸦的神授 (神秘·穿梭)</option>
                    </optgroup>
                    <optgroup label="终焉纪元·残缺命格（IF线限定）" id="apocalypse-blessings" style="display:none;">
                        <option value="狂战命格（残缺）" data-desc="【肉体极境】龙骸之躯：基础HP上限+200%，免疫物理暴击与强制位移。痛觉熔炉：受到的所有伤害按1:1比例转化为SP。权能·逆鳞血怒：强制吸收半径100尺内所有友方目标即将受到的下一次致命伤害。代价：血怒状态下每轮流失10%最大HP，极易被魔潮污染导致敌我不分，必须依赖【圣女】的持续净化与治愈来维持理智与生命。">狂战命格 (残缺·肉体极境)</option>
                        <option value="贤者命格（残缺）" data-desc="【魔法至高】元素重构：施法无需咏唱，可强行将敌方释放的魔法拆解为基础魔力粒子。权能·万象真理(残缺)：展开半径50尺的真理领域，领域内所有敌方目标的隐形、无敌、护盾机制被强制中止，并暴露出法则层面的致命弱点（持续3轮，每日限1次）。代价：MP上限被锁死，真理领域消耗极大，释放期间自身无法移动和防御，必须依赖【狂战】拉扯空间与【勇者】的贴身保护。">贤者命格 (残缺·魔法至高)</option>
                        <option value="圣女命格（残缺）" data-desc="【绝对希望】绝对无垢：免疫一切魔潮污染、即死诅咒与精神控制。权能·神圣链接：将自身生命线与其他四位承载者绑定，只要圣女存活其余四人免疫致死毒素与精神崩溃；每轮自动为链接者驱散一层负面状态。权能·破晓之光：瞬间清空区域内所有魔潮浓度，瘫痪低阶魔物。代价：毫无攻击力与自保能力，队友承受的溢出伤害按比例反馈到圣女身上。">圣女命格 (残缺·绝对希望)</option>
                        <option value="神射命格（残缺）" data-desc="【超视距打击】真龙之瞳：无视地形与隐蔽，视距扩大至万尺，攻击无视风向、重力与常规物理屏障。权能·陨星死劫：射出由纯粹法则凝聚的一箭，必须命中【贤者】解析出的致命弱点标记，命中后强制粉碎目标的史诗/传说级魔导装甲或规则级防御屏障（持续1轮）。代价：攻击频率极低，陨星死劫蓄力长达1个完整回合，自身极其脆弱。">神射命格 (残缺·超视距打击)</option>
                        <option value="勇者命格（残缺）" data-desc="【战力极限】兵刃共鸣：接触任何武器即可瞬间掌握其最高阶武技，所有物理攻击检定自动获得优势。权能·绝境斩杀：每日1次，勇者化为不可被选中的流光，对目标进行无视防御判定的终极斩首一击；若目标处于护甲清零状态则触发法则级即死判定，否则造成等于目标已损失HP百分比的真实伤害。代价：绝境斩杀后勇者将陷入数小时严重力竭（全属性-50%）。">勇者命格 (残缺·战力极限)</option>
                    </optgroup>
                </select>
                <div class="jrpg-blessing-detail" id="blessing-detail">无任何额外加成。以纯粹凡人之躯踏入世界。</div>
                <input type="text" class="jrpg-cc-input" id="cc-custom-trait" placeholder="或手写自定义加护/特质(需自行描述效果)...">

                <label class="jrpg-cc-label" style="margin-top:15px;">世界时期 <span style="font-weight:normal;color:#7f8c8d;">(决定开局局势)</span></label>
                <select class="jrpg-cc-select" id="cc-era" onchange="updateEraDetail()">
                    <option value="平静期" data-tension="10" data-desc="三国之间贸易正常流通，冒险者公会任务量稳定，新大陆消息尚未引发恐慌。各国民众生活如常，警惕性低，外来者受欢迎。世界处于难得的和平窗口——但历史告诉我们，风暴总是在平静中酝酿。">平静期 — 风平浪静的日常 (紧张度0~20)</option>
                    <option value="暗流期" data-tension="35" data-desc="新大陆殖民摩擦开始浮出水面，帝国与城邦之间关系趋于紧张；民间流传魔王即将苏醒的预言；冒险者公会开始增发莫尔加纳相关任务。商人开始观望，边境军队戒备提升，教会内部讨论预言的声音增加。" selected>暗流期 — 预言初现的不安 (紧张度21~40) ★推荐</option>
                    <option value="动荡期" data-tension="50" data-desc="至少一处爆发公开冲突；莫尔加纳魔潮出现异常波动，渡海魔兽频率增加；四大传说存在被各方势力秘密关注。难民开始出现，部分商路关闭，各国军队集结；教会异端审判庭活动频繁。这是冒险者最活跃也最危险的时期。">动荡期 — 战火蔓延的混乱 (紧张度41~60)</option>
                    <option value="危机期" data-tension="70" data-desc="主大陆局势接近战争边缘；莫尔加纳深处确认出现魔王降世前兆；冒险者公会向全大陆发出最高级警报；各国开始秘密寻访本代传说存在。战争气氛弥漫，普通人开始囤粮，贵族们转移资产；时钟塔召开紧急六席会议。">危机期 — 魔王前兆的恐慌 (紧张度61~80)</option>
                    <option value="决战期" data-tension="90" data-desc="魔王降世或大陆级战争已爆发；世界命运悬而未决；四大传说存在是否齐备直接决定大陆存亡。全大陆进入战时状态，平民逃难，军队集结，各国暂时搁置争端面对共同威胁。每一天都可能是最后一天。">决战期 — 终焉之战 (紧张度81~100)</option>
                </select>
                <div class="jrpg-blessing-detail" id="era-detail" style="border-left-color:#8e44ad;">新大陆殖民摩擦开始浮出水面，帝国与城邦之间关系趋于紧张；民间流传魔王即将苏醒的预言；冒险者公会开始增发莫尔加纳相关任务。商人开始观望，边境军队戒备提升，教会内部讨论预言的声音增加。</div>
            </div>

            <!-- ====== 第5页：行囊 ====== -->
            <div id="content5" class="jrpg-tab-panel">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
                    <label class="jrpg-cc-label" style="margin:0;">初始资金: <span id="disp-money-shop" style="color:#d35400; font-size:16px;">10</span> 银盾</label>
                    <span style="font-size:12px; color:#7f8c8d;">(按等级计算: 10 + (等级-1)×5)</span>
                </div>

                <label class="jrpg-cc-label" style="border-bottom:1px dashed #d2b48c; padding-bottom:5px;">快捷装备包 <span style="font-weight:normal;color:#7f8c8d;">(一键购入)</span></label>
                <div class="jrpg-kit-box">
                    <div class="jrpg-kit-btn" onclick="buyKit('warrior')">
                        <div class="kit-name">⚔ 战士包</div>
                        <div>铁制武器 + 木盾 + 行囊</div>
                        <div class="kit-cost">总计 8 银盾</div>
                    </div>
                    <div class="jrpg-kit-btn" onclick="buyKit('ranger')">
                        <div class="kit-name">🏹 猎人包</div>
                        <div>短弓箭囊 + 行囊 + 药剂×2</div>
                        <div class="kit-cost">总计 10 银盾</div>
                    </div>
                    <div class="jrpg-kit-btn" onclick="buyKit('mage')">
                        <div class="kit-name">🔮 法师包</div>
                        <div>法杖 + 法袍 + 教本</div>
                        <div class="kit-cost">总计 23 银盾</div>
                    </div>
                    <div class="jrpg-kit-btn" onclick="buyKit('priest')">
                        <div class="kit-name">✝ 神官包</div>
                        <div>圣徽 + 法袍 + 药剂×3</div>
                        <div class="kit-cost">总计 13 银盾</div>
                    </div>
                    <div class="jrpg-kit-btn" onclick="buyKit('scout')">
                        <div class="kit-name">🗡 斥候包</div>
                        <div>铁制武器 + 工具组 + 行囊</div>
                        <div class="kit-cost">总计 12 银盾</div>
                    </div>
                    <div class="jrpg-kit-btn" onclick="buyKit('heavy')">
                        <div class="kit-name">🛡 重装包</div>
                        <div>铁制武器 + 锁子甲 + 药剂×2</div>
                        <div class="kit-cost">总计 34 银盾</div>
                    </div>
                </div>

                <label class="jrpg-cc-label" style="border-bottom:1px dashed #d2b48c; padding-bottom:5px;">单品购买</label>
                <div class="jrpg-shop-grid">
                    <div class="jrpg-shop-item"><span>铁制武器 (剑/斧/矛)</span><div><span class="jrpg-shop-price">2银</span><button class="jrpg-btn-sm" onclick="buyItem('铁制武器',2)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>短弓与箭囊</span><div><span class="jrpg-shop-price">3银</span><button class="jrpg-btn-sm" onclick="buyItem('短弓与箭囊',3)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>木质圆盾 (防+1)</span><div><span class="jrpg-shop-price">1银</span><button class="jrpg-btn-sm" onclick="buyItem('木质圆盾',1)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>冒险者皮甲 (防+1)</span><div><span class="jrpg-shop-price">10银</span><button class="jrpg-btn-sm" onclick="buyItem('冒险者皮甲',10)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>制式锁子甲 (防+3)</span><div><span class="jrpg-shop-price">30银</span><button class="jrpg-btn-sm" onclick="buyItem('制式锁子甲',30)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>初级法杖</span><div><span class="jrpg-shop-price">5银</span><button class="jrpg-btn-sm" onclick="buyItem('初级法杖',5)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>神明圣徽</span><div><span class="jrpg-shop-price">2银</span><button class="jrpg-btn-sm" onclick="buyItem('神明圣徽',2)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>学徒法袍 (微弱魔抗)</span><div><span class="jrpg-shop-price">8银</span><button class="jrpg-btn-sm" onclick="buyItem('学徒法袍',8)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>基础术式教本</span><div><span class="jrpg-shop-price">10银</span><button class="jrpg-btn-sm" onclick="buyItem('基础术式教本',10)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>初级治疗药剂 (1d8HP)</span><div><span class="jrpg-shop-price">1银</span><button class="jrpg-btn-sm" onclick="buyItem('初级治疗药剂',1)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>通用解毒剂</span><div><span class="jrpg-shop-price">2银</span><button class="jrpg-btn-sm" onclick="buyItem('通用解毒剂',2)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>斥候工具组 (开锁等)</span><div><span class="jrpg-shop-price">5银</span><button class="jrpg-btn-sm" onclick="buyItem('斥候工具组',5)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>冒险者行囊 (睡袋干粮)</span><div><span class="jrpg-shop-price">5银</span><button class="jrpg-btn-sm" onclick="buyItem('冒险者行囊',5)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>魔导维修工具</span><div><span class="jrpg-shop-price">4银</span><button class="jrpg-btn-sm" onclick="buyItem('魔导维修工具',4)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>绳索(15米)</span><div><span class="jrpg-shop-price">1银</span><button class="jrpg-btn-sm" onclick="buyItem('绳索',1)">+</button></div></div>
                    <div class="jrpg-shop-item"><span>火把×5</span><div><span class="jrpg-shop-price">1银</span><button class="jrpg-btn-sm" onclick="buyItem('火把×5',1)">+</button></div></div>
                </div>

                <div class="jrpg-inv-display">
                    <strong>已购物品：</strong><span id="disp-inventory">空无一物</span>
                    <div style="margin-top:8px;"><button class="jrpg-btn-sm" style="width: auto; padding: 4px 12px; font-size: 12px;" onclick="clearInventory()">清空重选</button></div>
                </div>
            </div>

            <!-- ====== 第6页：伙伴 (中度自定义 + 详细数值) ====== -->
            <div id="content6" class="jrpg-tab-panel">
                <label class="jrpg-cc-label" style="border-bottom:1px dashed #d2b48c; padding-bottom:5px;">招募初始伙伴 <span style="font-weight:normal;color:#7f8c8d;">(勾选后可编辑主要信息，并可查看详细数值)</span></label>
                <div class="jrpg-npc-grid" id="npc-grid">
                    <!-- 塞西莉亚 -->
                    <div class="jrpg-npc-card" id="npc-card-cecilia">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="cecilia" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">塞西莉亚 (银发少女)</div>
                                <div class="jrpg-npc-desc">精灵 / 元素法师。寻找特定草药而离开密林，清冷但对外界充满好奇。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="塞西莉亚·星织">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="精灵">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="元素法师">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="寻找特定草药而离开密林，清冷但对外界充满好奇。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('cecilia')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-cecilia"></div>
                    </div>

                    <!-- 阿奎娅 -->
                    <div class="jrpg-npc-card" id="npc-card-aqua">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="aqua" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">阿奎娅 (浅海逃生者)</div>
                                <div class="jrpg-npc-desc">海妖 / 斥候。逃离深海阶级跑到陆地，贪财但关键时刻讲义气。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="阿奎娅">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="海妖">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="斥候">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="逃离深海阶级跑到陆地，贪财但关键时刻讲义气。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('aqua')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-aqua"></div>
                    </div>

                    <!-- 卡拉克 -->
                    <div class="jrpg-npc-card" id="npc-card-kalak">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="kalak" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">卡拉克 (见习祭司)</div>
                                <div class="jrpg-npc-desc">蜥蜴种 / 神官。为完成蜕皮试炼而离巢，沉稳、忠诚，信仰大蛇母。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="卡拉克">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="蜥蜴种">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="神官">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="为完成蜕皮试炼而离巢，沉稳、忠诚，信仰大蛇母。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('kalak')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-kalak"></div>
                    </div>

                    <!-- 恩雅 -->
                    <div class="jrpg-npc-card" id="npc-card-enya">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="enya" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">恩雅 (野性猎手)</div>
                                <div class="jrpg-npc-desc">原始人类 / 狂战士。为了证明勇武踏上旅途，充满野性。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="恩雅">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="原始人类">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="狂战士">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="为了证明勇武踏上旅途，充满野性。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('enya')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-enya"></div>
                    </div>

                    <!-- 铜须 -->
                    <div class="jrpg-npc-card" id="npc-card-copper">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="copper" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">铜须 (年轻铁匠)</div>
                                <div class="jrpg-npc-desc">矮人 / 战士。固执的年轻矮人工匠，为了寻找传说金属离开故乡。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="铜须·巴拉库兹">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="矮人">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="战士">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="固执的年轻矮人工匠，为了寻找传说金属离开故乡。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('copper')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-copper"></div>
                    </div>

                    <!-- 锐眼·卡尔 -->
                    <div class="jrpg-npc-card" id="npc-card-karl">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="karl" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">锐眼·卡尔 (被放逐者)</div>
                                <div class="jrpg-npc-desc">鹰族兽人 / 猎人。因故被氏族放逐，沉默寡言但箭术精准。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="锐眼·卡尔">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="鹰族兽人">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="猎人">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="因故被氏族放逐，沉默寡言但箭术精准。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('karl')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-karl"></div>
                    </div>

                    <!-- 瑟菲 -->
                    <div class="jrpg-npc-card" id="npc-card-sephi">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="sephi" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">瑟菲 (恐高的信使)</div>
                                <div class="jrpg-npc-desc">翼民 / 斥候。患有恐高症的翼民，不敢飞太高，只能做跑腿工作。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="瑟菲">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="翼民">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="斥候">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="患有恐高症的翼民，不敢飞太高，只能做跑腿工作。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('sephi')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-sephi"></div>
                    </div>

                    <!-- 瓦伦 -->
                    <div class="jrpg-npc-card" id="npc-card-valen">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="valen" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">瓦伦 (年轻骑士)</div>
                                <div class="jrpg-npc-desc">龙裔 / 骑士。来自极北，寻找失踪族长而来到南方，坚韧可靠。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="瓦伦·霜牙">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="龙裔">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="骑士">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="来自极北，寻找失踪族长而来到南方，坚韧可靠。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('valen')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-valen"></div>
                    </div>

                    <!-- 皮平 -->
                    <div class="jrpg-npc-card" id="npc-card-pipin">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="pipin" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">皮平 (流浪厨师)</div>
                                <div class="jrpg-npc-desc">半身人 / 药剂师。热爱美食，背着铁锅旅行，精通草药和调料。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="皮平">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="半身人">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="药剂师">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="热爱美食，背着铁锅旅行，精通草药和调料。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('pipin')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-pipin"></div>
                    </div>

                    <!-- 艾莉亚 -->
                    <div class="jrpg-npc-card" id="npc-card-aria">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="aria" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">艾莉亚 (隐姓埋名者)</div>
                                <div class="jrpg-npc-desc">血族 / 魔剑士。隐藏身份流浪，表面厌世，内心渴望温暖。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="艾莉亚·诺克提亚">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="血族">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="魔剑士">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="隐藏身份流浪，表面厌世，内心渴望温暖。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('aria')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-aria"></div>
                    </div>

                    <!-- 嘟拉 -->
                    <div class="jrpg-npc-card" id="npc-card-dura">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="dura" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">嘟拉 (逃跑的奴隶)</div>
                                <div class="jrpg-npc-desc">鱼人 / 斥候。从海妖奴役中逃离，对陆地充满好奇且忠诚。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="嘟拉">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="鱼人">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="斥候">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="从海妖奴役中逃离，对陆地充满好奇且忠诚。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('dura')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-dura"></div>
                    </div>

                    <!-- 艾琳 -->
                    <div class="jrpg-npc-card" id="npc-card-erin">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="erin" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">艾琳 (青梅竹马)</div>
                                <div class="jrpg-npc-desc">人类 / 神官。一同长大的玩伴，性格温柔，是最坚实的后盾。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="艾琳">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="人类">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="神官">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="一同长大的玩伴，性格温柔，是最坚实的后盾。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('erin')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-erin"></div>
                    </div>

                    <!-- 爱丽丝（落难王女）— 但用户未提供详细数据，我保留原样无详情按钮 -->
                    <div class="jrpg-npc-card" id="npc-card-alice">
                        <div class="jrpg-npc-card-header">
                            <input type="checkbox" class="npc-checkbox" data-npc-id="alice" onchange="toggleNpcEdit(this)">
                            <div class="jrpg-npc-info">
                                <div class="jrpg-npc-name">爱丽丝 (落难王女)</div>
                                <div class="jrpg-npc-desc">人类 / 无职业。暂时没有派系支持的落难王女，似乎隐藏着秘密。</div>
                            </div>
                        </div>
                        <div class="jrpg-npc-edit-zone">
                            <label>姓名</label>
                            <input type="text" class="jrpg-cc-input npc-edit-name" value="爱丽丝·阿尔比恩">
                            <label>种族</label>
                            <input type="text" class="jrpg-cc-input npc-edit-race" value="人类">
                            <label>职业</label>
                            <input type="text" class="jrpg-cc-input npc-edit-class" value="无职业">
                            <label>背景描述</label>
                            <input type="text" class="jrpg-cc-input npc-edit-desc" value="暂时没有派系支持的落难王女，似乎隐藏着秘密。">
                        </div>
                        <div class="jrpg-npc-detail-toggle">
                            <button onclick="toggleNpcDetail('alice')">📊 查看详细数值</button>
                        </div>
                        <div class="jrpg-npc-detail-zone" id="detail-alice"></div>
                    </div>

<!-- 莉莉丝 · 诺恩（默认隐藏，仅魔女学徒可见） -->
<div class="jrpg-npc-card" id="npc-card-lilith" style="display:none;">
    <div class="jrpg-npc-card-header">
        <input type="checkbox" class="npc-checkbox" data-npc-id="lilith" onchange="toggleNpcEdit(this)">
        <div class="jrpg-npc-info">
            <div class="jrpg-npc-name">莉莉丝·诺恩 (魔女导师)</div>
            <div class="jrpg-npc-desc">人类 / 魔女。全大陆教会头号通缉犯，臭名昭著的魔女候选。</div>
        </div>
    </div>
    <div class="jrpg-npc-edit-zone">
        <label>姓名</label>
        <input type="text" class="jrpg-cc-input npc-edit-name" value="莉莉丝·诺恩">
        <label>种族</label>
        <input type="text" class="jrpg-cc-input npc-edit-race" value="人类">
        <label>职业</label>
        <input type="text" class="jrpg-cc-input npc-edit-class" value="魔女">
        <label>背景描述</label>
        <input type="text" class="jrpg-cc-input npc-edit-desc" value="全大陆教会头号通缉犯，臭名昭著的魔女候选。">
    </div>
    <div class="jrpg-npc-detail-toggle">
        <button onclick="toggleNpcDetail('lilith')">📊 查看详细数值</button>
    </div>
    <div class="jrpg-npc-detail-zone" id="detail-lilith"></div>
</div>


                </div>

                <label class="jrpg-cc-label" style="margin-top:15px;">从零缔造羁绊 <span style="font-weight:normal;color:#7f8c8d;">(快速自定义一位伙伴)</span></label>
                <div class="jrpg-custom-companion-box">
                    <div class="jrpg-grid-2" style="margin-bottom: 8px;">
                        <div>
                            <label style="font-size:11px; color:#6b4e31;">伙伴姓名</label>
                            <input type="text" class="jrpg-cc-input" id="cc-comp-name" placeholder="例：莉娜" style="margin-bottom: 0;">
                        </div>
                        <div>
                            <label style="font-size:11px; color:#6b4e31;">种族</label>
                            <input type="text" class="jrpg-cc-input" id="cc-comp-race" placeholder="例：半身人" style="margin-bottom: 0;">
                        </div>
                    </div>
                    <div class="jrpg-grid-2" style="margin-bottom: 8px;">
                        <div>
                            <label style="font-size:11px; color:#6b4e31;">职业</label>
                            <input type="text" class="jrpg-cc-input" id="cc-comp-class" placeholder="例：游侠" style="margin-bottom: 0;">
                        </div>
                        <div>
                            <label style="font-size:11px; color:#6b4e31;">与主角关系</label>
                            <input type="text" class="jrpg-cc-input" id="cc-comp-relation" placeholder="例：救命恩人" style="margin-bottom: 0;">
                        </div>
                    </div>
                    <label style="font-size:11px; color:#6b4e31;">背景描述</label>
                    <textarea class="jrpg-cc-textarea" id="cc-comp-desc" placeholder="简要描述这位伙伴的背景、性格、与主角的渊源..." style="min-height:60px; margin-bottom: 0;"></textarea>
                </div>
            </div>

            <!-- ====== 第7页：英灵 ====== -->
            <div id="content7" class="jrpg-tab-panel">
                <label class="jrpg-cc-label" style="border-bottom:1px dashed #d2b48c; padding-bottom:5px;">选择指引英灵 <span style="font-weight:normal;color:#7f8c8d;">(仅能选择一位)</span></label>
                <p style="font-size:12px; color:#7f8c8d; margin-bottom:12px; line-height:1.5;">英灵是历代英雄死后凝聚的意志残响，将在你的冒险旅途中提供经验指引。每位英灵有独特的擅长领域和干涉能力。通过杀戮积攒残响之力后，英灵可短暂实体化干涉现实。</p>

                <div class="jrpg-npc-grid" id="spirit-grid">
                    <label class="jrpg-spirit-card" id="spirit-card-none">
                        <input type="radio" name="hero-spirit" value="" checked onchange="selectHeroSpirit(this)">
                        <div class="jrpg-npc-info">
                            <div class="jrpg-npc-name" style="color:#7f8c8d;">◇ 独自前行</div>
                            <div class="jrpg-npc-desc">不选择任何英灵指引，以纯粹凡人之躯踏入世界。没有来自过去的声音，也没有额外的羁绊。</div>
                        </div>
                    </label>
                    <label class="jrpg-spirit-card" id="spirit-card-rayne">
                        <input type="radio" name="hero-spirit" value="英灵/初代勇者雷恩" onchange="selectHeroSpirit(this)">
                        <div class="jrpg-npc-info">
                            <div class="jrpg-npc-name">⚔ 初代勇者·雷恩</div>
                            <div class="jrpg-npc-desc">满嘴烂话却被强加命格的底层佣兵，死于无休止试炼的倒霉蛋。<br><b>擅长：</b>无限制格斗技巧、体力压榨、逃跑路线规划、力量/体质分配建议。</div>
                            <div class="jrpg-spirit-quote" style="color:#d35400;">「打不过就跑，不丢人。保护好你自己就行了。」</div>
                        </div>
                    </label>
                    <label class="jrpg-spirit-card" id="spirit-card-satira">
                        <input type="radio" name="hero-spirit" value="英灵/第四代魔女莎提拉" onchange="selectHeroSpirit(this)">
                        <div class="jrpg-npc-info">
                            <div class="jrpg-npc-name">🌙 第四代魔女·莎提拉</div>
                            <div class="jrpg-npc-desc">因憎恨而觉醒异端之力，自愿死于爱人剑下的偏执魔女。<br><b>擅长：</b>死灵术与暗属性魔法、瓦解圣光结界、诅咒投放、智力/体质分配建议。</div>
                            <div class="jrpg-spirit-quote" style="color:#8e44ad;">「死亡不是终结，只是听话的开始。」</div>
                        </div>
                    </label>
                    <label class="jrpg-spirit-card" id="spirit-card-sophia">
                        <input type="radio" name="hero-spirit" value="英灵/小圣女索菲亚" onchange="selectHeroSpirit(this)">
                        <div class="jrpg-npc-info">
                            <div class="jrpg-npc-name">✝ 小圣女·索菲亚</div>
                            <div class="jrpg-npc-desc">五百年前因透支神力夭折的圣女，胆怯却温柔的信仰指引者。<br><b>擅长：</b>圣光系神术理论、不死生物弱点、教会内部运作、感知属性分配建议。</div>
                            <div class="jrpg-spirit-quote" style="color:#27ae60;">「请一定要小心……我、我知道那种感觉……」</div>
                        </div>
                    </label>
                    <label class="jrpg-spirit-card" id="spirit-card-iris">
                        <input type="radio" name="hero-spirit" value="英灵/小魔王伊莉丝" onchange="selectHeroSpirit(this)">
                        <div class="jrpg-npc-info">
                            <div class="jrpg-npc-name">👿 小魔王·伊莉丝</div>
                            <div class="jrpg-npc-desc">历代最弱的第三代魔王，以幼小躯壳承载成熟意志，至死不愿认输的叛逆者。<br><b>擅长：</b>陷阱设计与机关布置、魔兽习性弱点、以弱胜强游击战术、莫尔加纳蚀骨域地形。</div>
                            <div class="jrpg-spirit-quote" style="color:#9b59b6;">「就这？就这点程度也想让本大爷认输？」</div>
                        </div>
                    </label>
                </div>

                <div id="spirit-status" style="margin-top:12px; padding:10px; background:rgba(39,174,96,0.1); border:1px solid #27ae60; border-radius:4px; font-size:13px; display:none;">
                    <span style="color:#27ae60;">✓ 已选择英灵：</span><span id="spirit-selected-name" style="font-weight:bold; color:#6b2e2e;"></span>
                    <div id="spirit-sync-status" style="margin-top:4px; font-size:11px; color:#7f8c8d;"></div>
                </div>

                <div style="margin-top:15px; padding:10px; background:rgba(139,107,74,0.08); border:1px dashed #8b6b4a; border-radius:4px; font-size:11px; color:#6b4e31; line-height:1.5;">
                    <b>◆ 残响之力机制</b><br>
                    · 通过杀戮汲取生命源质，转化为残响之力<br>
                    · 低残响时：英灵仅能进行微弱干涉（吹风、晃动物品、示警）<br>
                    · 满残响时：英灵可短暂实体化，施放生前绝技干涉现实<br>
                    · 实质干涉后残响清空，英灵将陷入沉睡
                </div>
            </div>

            <!-- ====== 第8页：主线任务（DLC） ====== -->
            <div id="content8" class="jrpg-tab-panel">
                <div style="display:flex; align-items:center; gap:10px; margin-bottom:12px; flex-wrap:wrap;">
                    <label class="jrpg-cc-label" style="margin:0; font-size:16px;">📜 主线任务 · 命运之线</label>
                    <span class="jrpg-dlc-badge">DLC 扩展内容</span>
                    <span style="font-size:11px; color:#7f8c8d; margin-left:auto;">当前章节：序章</span>
                </div>
                <p style="font-size:12px; color:#7f8c8d; margin-bottom:14px; line-height:1.5;">
                    以下为主线剧情脉络，随着冒险推进逐步解锁。每个任务完成后将推动世界进程，影响结局走向。
                    <span style="display:inline-block; background:#f1c40f; color:#4a3623; font-size:10px; padding:1px 8px; border-radius:10px; margin-left:6px;">v1.1</span>
                </p>

                <!-- ===== 主线开关 ===== -->
                <div style="margin-bottom: 16px; padding: 8px 12px; background: rgba(139,107,74,0.08); border-radius: 4px; display: flex; align-items: center; gap: 10px;">
                    <input type="checkbox" id="include-quest" checked style="width:18px; height:18px;" onchange="toggleMainQuestEntry(this.checked)">
                    <label for="include-quest" style="font-weight:bold; font-size:13px; color:#6b4e31; cursor:pointer;">在角色数据中包含当前主线信息</label>
                    <span style="font-size:11px; color:#7f8c8d; margin-left:auto;">勾选后，提交的角色卡将附加序章目标说明</span>
                </div>

                <!-- ===== 序章 ===== -->
                <div class="jrpg-quest-card dlc" style="border-left-color:#8e44ad;">
                    <div class="quest-title">
                        <span>🌀 序章 · 异界者的第一滴血与职业试炼</span>
                        <span style="font-size:10px; background:#8e44ad; color:#f4ebd8; padding:1px 8px; border-radius:10px;">当前</span>
                        <span style="font-size:10px; color:#7f8c8d; font-weight:normal; margin-left:auto;">进度 0%</span>
                    </div>
                    <div class="quest-meta">推荐等级 Lv.1 ｜ 起始地点：阿尔比恩王国边境小镇（石桥镇 / 灰鸥港）</div>
                    <div class="quest-desc">
                        <b>本源意志将你强行投放在阿尔比恩王国边境的某个偏远镇子的后巷。</b> 你手无寸铁，没有任何职业基础，连通用语都说得磕磕绊绊。
                        在这个等级森严、教权压迫的国度，一个无职业的流浪汉随时可能死于非命。你必须尽快找到门路，获取一份能立足的力量体系。
                    </div>
                    <div class="quest-reward">🏆 奖励：解锁第一个基础职业 ｜ 获得生锈武器 ｜ 少量铜盾与生存物资 ｜ 开启王国主线</div>
                    <div class="quest-progress">
                        <span>▸ 当前目标：完成角色创建，降临阿尔比恩边境，寻找导师</span>
                        <div style="position:relative; margin-top:4px;">
                            <span class="bar-label">0%</span>
                            <div class="bar" style="width:0%;"></div>
                        </div>
                    </div>
                </div>

                <!-- ===== 第一章 ===== -->
                <div class="jrpg-quest-card dlc" style="border-left-color:#2980b9;">
                    <div class="quest-title">
                        <span>⚔️ 第一章 · 第一桶金与染血的委托</span>
                        <span style="font-size:10px; background:#2980b9; color:#fff; padding:1px 8px; border-radius:10px;">主线</span>
                        <span style="font-size:10px; color:#7f8c8d; font-weight:normal; margin-left:auto;">🔒 未解锁</span>
                    </div>
                    <div class="quest-meta">推荐等级 Lv.2 ~ 4 ｜ 触发条件：完成「序章」</div>
                    <div class="quest-desc">
                        完成职业试炼后，你前往冒险者公会接取了人生中第一个看似简单的E级委托。然而在这个腐朽的王国里，最底层的委托往往隐藏着致命的谎言。
                        远超通告等级的敌人、见财起意的临时队友、试图克扣报酬的雇主——<b>这是你第一次真正面对伊瑟利亚的生存法则。</b>
                    </div>
                    <div class="quest-reward">🏆 奖励：银盾报酬 ｜ 经验值触发升级 ｜ 破旧皮甲或初级药剂 ｜ 指向王城的线索</div>
                    <div class="quest-progress" style="color:#95a5a6;">
                        <span>🔒 前置任务未完成</span>
                    </div>
                </div>

                <!-- ===== 第二章 ===== -->
                <div class="jrpg-quest-card dlc" style="border-left-color:#27ae60;">
                    <div class="quest-title">
                        <span>🌹 第二章 · 蔷薇镇的晨光与坎特伯里之信</span>
                        <span style="font-size:10px; background:#27ae60; color:#fff; padding:1px 8px; border-radius:10px;">主线</span>
                        <span style="font-size:10px; color:#7f8c8d; font-weight:normal; margin-left:auto;">🔒 未解锁</span>
                    </div>
                    <div class="quest-meta">推荐等级 Lv.5 ~ 7 ｜ 触发条件：完成「第一章」</div>
                    <div class="quest-desc">
                        你在上一次“染血的委托”中活了下来，并在战利品中发现了一封盖有王室禁卫军暗纹的密封信件。你的导师告诉你，这封信若是落入教会或西境公爵手中，你会死无全尸，但如果能把它亲手交到王都坎特伯里的王室禁卫军团长——兰斯·加兰德手中，你将获得难以想象的回报。你告别了导师，踏上了前往王都的商道。
                    </div>
                    <div class="quest-reward">🏆 奖励：精良武器 ｜ 大量经验（1-2级） ｜ 王都通行证 ｜ 兰斯·加兰德好感度</div>
                    <div class="quest-progress" style="color:#95a5a6;">
                        <span>🔒 前置任务未完成</span>
                    </div>
                </div>

                <!-- ===== 第三章 ===== -->
                <div class="jrpg-quest-card dlc" style="border-left-color:#9b59b6;">
                    <div class="quest-title">
                        <span>👑 第三章 · 王冠的裂痕与圣都的阴影</span>
                        <span style="font-size:10px; background:#9b59b6; color:#fff; padding:1px 8px; border-radius:10px;">主线</span>
                        <span style="font-size:10px; color:#7f8c8d; font-weight:normal; margin-left:auto;">🔒 未解锁</span>
                    </div>
                    <div class="quest-meta">推荐等级 Lv.8 ~ 12 ｜ 触发条件：完成「第二章」</div>
                    <div class="quest-desc">
                        你成功将信件交给了禁卫军团长兰斯·加兰德，获得了进入上城区的资格。然而，你还未来得及享受片刻的安宁，坎特伯里的大钟便敲响了丧钟——在位三十六年的阿尔比恩王爱德华离奇驾崩。王都全城戒严，四位子女各自的派系开始在暗中角力。而大圣堂内的教皇领也借机封锁了街区，异端审判庭的猎犬倾巢而出。加兰德出于信任，委托你在不暴露身份的情况下，调查国王死亡当晚大圣堂外围的异常动向。
                    </div>
                    <div class="quest-reward">🏆 奖励：进阶技能书 ｜ 跨越超凡阶（Lv5+） ｜ 阵营好感度 ｜ 金盾报酬 ｜ 揭开“王座轮盘”</div>
                    <div class="quest-progress" style="color:#95a5a6;">
                        <span>🔒 前置任务未完成</span>
                    </div>
                </div>

                <div style="margin-top:18px; padding:14px; background:rgba(230,126,34,0.08); border:2px dashed #e67e22; border-radius:6px; text-align:center;">
                    <div style="font-size:13px; font-weight:bold; color:#e67e22;">📦 后续 DLC 更新预告</div>
                    <div style="font-size:12px; color:#7f8c8d; margin-top:6px; line-height:1.6;">
                        ◆ 支线任务 · 英灵秘话（每位英灵的专属回忆篇章）<br>
                        ◆ 势力纷争 · 三国之弈（深度阵营剧情线）<br>
                        ◆ 失落纪元 · 遗迹之底（上古文明与魔王起源）<br>
                        ◆ 异界之门 · 超越者（跨位面威胁与隐藏结局）
                    </div>
                </div>

                <!-- ====== 🐑 咩咩大陆 DLC 开关 ====== -->
                <div style="margin-top:24px; padding:16px; background:rgba(155,89,182,0.08); border:2px solid #9b59b6; border-radius:8px;" id="meimei-dlc-panel">
                    <div style="display:flex; align-items:center; gap:12px; flex-wrap:wrap;">
                        <label class="jrpg-cc-label" style="margin:0; font-size:16px; color:#8e44ad;">🐑 咩咩大陆</label>
                        <span class="jrpg-dlc-badge" style="background:#9b59b6;">DLC 扩展内容</span>
                        <span style="font-size:11px; color:#7f8c8d;">伊瑟利亚世界极东的神秘大陆，童话法则下的无血战争之地。</span>
                    </div>
                    <div style="margin-top:12px; display:flex; align-items:center; gap:12px;">
                        <input type="checkbox" id="enable-meimei-dlc" style="width:18px; height:18px;" onchange="toggleMeimeiDLC(this.checked)">
                        <label for="enable-meimei-dlc" style="font-weight:bold; font-size:14px; color:#8e44ad; cursor:pointer;">启用咩咩大陆扩展内容</label>
                        <span style="font-size:11px; color:#7f8c8d;">勾选后将解锁咩咩大陆职业、降临地点及专属预设，并同步世界书条目。</span>
                    </div>
                    <div id="meimei-dlc-desc" style="display:none; margin-top:12px; padding:10px; background:rgba(155,89,182,0.05); border:1px dashed #9b59b6; border-radius:4px; font-size:12px; color:#4a3623; max-height:200px; overflow-y:auto; line-height:1.5;"></div>
                </div>

                <!-- ====== 🔥 大炎龙朝 DLC 开关 ====== -->
                <div style="margin-top:24px; padding:16px; background:rgba(192,57,43,0.08); border:2px solid #c0392b; border-radius:8px;" id="dayan-dlc-panel">
                    <div style="display:flex; align-items:center; gap:12px; flex-wrap:wrap;">
                        <label class="jrpg-cc-label" style="margin:0; font-size:16px; color:#c0392b;">🔥 大炎龙朝</label>
                        <span class="jrpg-dlc-badge" style="background:#c0392b;">DLC 扩展内容</span>
                        <span style="font-size:11px; color:#7f8c8d;">乌尔坎极东半岛，炎祖瓦尔格里姆改造的龙脉国度，龙血九品、炎术士与铁冠卫之地。</span>
                    </div>
                    <div style="margin-top:12px; display:flex; align-items:center; gap:12px;">
                        <input type="checkbox" id="enable-dayan-dlc" style="width:18px; height:18px;" onchange="toggleDayanDLC(this.checked)">
                        <label for="enable-dayan-dlc" style="font-weight:bold; font-size:14px; color:#c0392b; cursor:pointer;">启用大炎龙朝扩展内容</label>
                        <span style="font-size:11px; color:#7f8c8d;">勾选后将解锁炎脉龙裔种族、炎术士/炎祖祭司/炎脉武士/铁冠卫职业、大炎十二州地点，并同步世界书条目。</span>
                    </div>
                    <div id="dayan-dlc-desc" style="display:none; margin-top:12px; padding:10px; background:rgba(192,57,43,0.05); border:1px dashed #c0392b; border-radius:4px; font-size:12px; color:#4a3623; max-height:200px; overflow-y:auto; line-height:1.5;"></div>
                </div>

                <!-- ====== 🌑 终焉纪元 DLC 开关（IF线） ====== -->
                <div style="margin-top:24px; padding:16px; background:rgba(44,62,80,0.08); border:2px solid #2c3e50; border-radius:8px;" id="apocalypse-dlc-panel">
                    <div style="display:flex; align-items:center; gap:12px; flex-wrap:wrap;">
                        <label class="jrpg-cc-label" style="margin:0; font-size:16px; color:#2c3e50;">🌑 终焉纪元 (IF线)</label>
                        <span class="jrpg-dlc-badge" style="background:#2c3e50;">DLC 扩展内容</span>
                        <span style="font-size:11px; color:#7f8c8d;">IF世界线·圣光历1800年。魔王已封神，世界沦为牧场。你将在伪神的阴影下挣扎求生。</span>
                    </div>
                    <div style="margin-top:12px; display:flex; align-items:center; gap:12px;">
                        <input type="checkbox" id="enable-apocalypse-dlc" style="width:18px; height:18px;" onchange="toggleApocalypseDLC(this.checked)">
                        <label for="enable-apocalypse-dlc" style="font-weight:bold; font-size:14px; color:#2c3e50; cursor:pointer;">启用终焉纪元扩展内容</label>
                        <span style="font-size:11px; color:#7f8c8d;">勾选后将解锁IF线世界观设定、终焉纪元时期选项、深渊神术体系，并同步世界书条目。</span>
                    </div>
                    <div id="apocalypse-dlc-desc" style="display:none; margin-top:12px; padding:10px; background:rgba(44,62,80,0.05); border:1px dashed #2c3e50; border-radius:4px; font-size:12px; color:#4a3623; max-height:250px; overflow-y:auto; line-height:1.5;"></div>
                </div>
            </div>

        </div><!-- /jrpg-tabs-content -->

        <!-- ===== 提交按钮 ===== -->
        <button class="jrpg-submit" onclick="submitCC()">⚡ 签订契约 · 降临异界 ⚡</button>

        <!-- ===== 结果面板 ===== -->
        <div class="jrpg-result-box" id="jrpg-result-box" style="display:none;">
            <label class="jrpg-cc-label" style="color:#27ae60;">✅ 角色数据已生成！请复制以下内容发送给AI：</label>
            <textarea id="jrpg-result-text" readonly></textarea>
            <button class="jrpg-copy-btn" onclick="copyResult()">📋 一键复制到剪贴板</button>
            <div style="font-size:12px; color:#7f8c8d; margin-top:10px; line-height: 1.4;">复制后粘贴到聊天输入框并发送，AI将为你生成开场白并初始化队伍数据。</div>
        </div>

    </div><!-- /jrpg-cc-wrapper -->

    <script>
        // ============================================================
        //  全局状态
        // ============================================================
        var baseAttrs = { str: 8, dex: 8, con: 8, int: 8, wis: 8, cha: 8 };
        var raceBonus = { str: 0, dex: 0, con: 0, int: 0, wis: 0, cha: 0 };
        var ccPoints = 20;
        var myMoney = 10;
        var baseSP = 0;
        var usedSP = 0;
        var selectedSkills = [];
        var inventory = {};
        var finalHP = 0,
            finalMP = 0;
        var allocatedJobLevels = { main: 1, sub1: 0, sub2: 0 };

        var isTransmigrationLocked = false;

        // ============================================================
        //  英灵系统
        // ============================================================
        var selectedSpirit = '';
        var spiritNames = {
            '英灵/初代勇者雷恩': '初代勇者·雷恩',
            '英灵/第四代魔女莎提拉': '第四代魔女·莎提拉',
            '英灵/小圣女索菲亚': '小圣女·索菲亚',
            '英灵/小魔王伊莉丝': '小魔王·伊莉丝'
        };
        var allSpiritEntries = [
            '英灵/初代勇者雷恩',
            '英灵/第四代魔女莎提拉',
            '英灵/小圣女索菲亚',
            '英灵/小魔王伊莉丝'
        ];
        var spiritDefaultContents = {
            '英灵/初代勇者雷恩': '初代勇者雷恩的英灵残响。擅长无限制格斗与逃跑路线规划。',
            '英灵/第四代魔女莎提拉': '第四代魔女莎提拉的英灵残响。精通死灵术与暗属性魔法。',
            '英灵/小圣女索菲亚': '小圣女索菲亚的英灵残响。擅长圣光神术与不死生物弱点。',
            '英灵/小魔王伊莉丝': '小魔王伊莉丝的英灵残响。精通陷阱与以弱胜强战术。'
        };

        async function ensureSpiritEntry(wbName, entryName) {
            try {
                const entries = await getWorldbook(wbName);
                const exists = entries.some(e => e.name === entryName);
                if (!exists) {
                    const defaultContent = spiritDefaultContents[entryName] || '';
                    await createWorldbookEntries(wbName, [{
                        name: entryName,
                        enabled: false,
                        content: defaultContent,
                        strategy: { type: 'constant', keys: [], keys_secondary: { logic: 'and_any', keys: [] }, scan_depth: 'same_as_global' },
                        position: { type: 'before_character_definition', role: 'system', depth: 0, order: 0 },
                        probability: 100,
                        recursion: { prevent_incoming: false, prevent_outgoing: false, delay_until: null },
                        effect: { sticky: null, cooldown: null, delay: null }
                    }]);
                    console.log(`✅ 已创建英灵条目: ${entryName}`);
                }
            } catch (e) {
                console.error(`⚠ 确保条目 ${entryName} 失败:`, e);
                throw e;
            }
        }

        async function setWIEntryField(wbName, entryName, field, value) {
            try {
                await ensureSpiritEntry(wbName, entryName);
                const entries = await getWorldbook(wbName);
                const target = entries.find(e => e.name === entryName);
                if (!target) throw new Error(`条目 ${entryName} 创建后仍不存在`);
                target[field] = value;
                await replaceWorldbook(wbName, entries);
            } catch (e) {
                console.error(`[英灵] 修改字段失败 (${wbName}/${entryName}):`, e);
                throw e;
            }
        }

        var questEntryNames = ['主线推进协议', '主线任务管理器'];

        async function ensureQuestEntry(wbName, entryName, enabled) {
            const entries = await getWorldbook(wbName);
            let target = entries.find(e => e.name === entryName);
            if (!target) {
                await createWorldbookEntries(wbName, [{
                    name: entryName,
                    enabled: enabled,
                    content: '',
                    strategy: { type: 'constant', keys: [], keys_secondary: { logic: 'and_any', keys: [] }, scan_depth: 'same_as_global' },
                    position: { type: 'before_character_definition', role: 'system', depth: 0, order: 0 },
                    probability: 100,
                    recursion: { prevent_incoming: false, prevent_outgoing: false, delay_until: null },
                    effect: { sticky: null, cooldown: null, delay: null }
                }]);
                console.log(`✅ 已自动创建“${entryName}”条目`);
            } else {
                target.enabled = enabled;
                await replaceWorldbook(wbName, entries.map(e => e.name === entryName ? target : e));
            }
        }

        async function toggleMainQuestEntry(checked) {
            try {
                for (const name of questEntryNames) {
                    await ensureQuestEntry('伊瑟利亚', name, checked);
                }
                console.log(`✅ 主线相关条目已${checked ? '启用' : '禁用'}`);
            } catch (e) {
                console.error('⚠ 切换主线条目失败:', e);
            }
        }

        async function selectHeroSpirit(radio) {
            const newSpirit = radio.value;
            const statusBox = document.getElementById('spirit-status');
            const nameSpan = document.getElementById('spirit-selected-name');
            const syncStatus = document.getElementById('spirit-sync-status');

            document.querySelectorAll('.jrpg-spirit-card').forEach(card => card.classList.remove('selected'));
            radio.closest('.jrpg-spirit-card').classList.add('selected');

            if (!newSpirit) {
                statusBox.style.display = 'none';
                selectedSpirit = '';
            } else {
                statusBox.style.display = 'block';
                nameSpan.innerText = spiritNames[newSpirit] || newSpirit;
                syncStatus.innerText = '正在同步世界书设置...';
                syncStatus.style.color = '#7f8c8d';
                selectedSpirit = newSpirit;
            }

            try {
                for (const name of allSpiritEntries) {
                    await setWIEntryField('伊瑟利亚', name, 'enabled', false);
                }
                if (newSpirit) {
                    await setWIEntryField('伊瑟利亚', newSpirit, 'enabled', true);
                    syncStatus.innerText = '✓ 世界书已同步';
                    syncStatus.style.color = '#27ae60';
                } else {
                    syncStatus.innerText = '✓ 已关闭所有英灵';
                    syncStatus.style.color = '#27ae60';
                }
            } catch (err) {
                console.error('英灵条目切换失败:', err);
                syncStatus.innerText = '⚠ 同步失败: ' + (err.message || err);
                syncStatus.style.color = '#c0392b';
            }
        }

        (async function initAllSpiritEntries() {
            for (const name of allSpiritEntries) {
                try {
                    await ensureSpiritEntry('伊瑟利亚', name);
                } catch (e) {
                    console.error(`初始化英灵条目 ${name} 失败:`, e);
                }
            }
            console.log('✅ 英灵条目完整性检查完成');
        })();

        // ============================================================
        //  NPC 编辑展开 (原)
        // ============================================================
        function toggleNpcEdit(checkbox) {
            var card = checkbox.closest('.jrpg-npc-card');
            if (checkbox.checked) {
                card.classList.add('expanded');
            } else {
                card.classList.remove('expanded');
            }
        }

        // ============================================================
        //  新增：详细数值展示 (伙伴)
        // ============================================================
        // 伙伴详细数据（与用户提供一致）
        var npcDetails = {
            cecilia: {
                name: '塞西莉亚·星织',
                race: '精灵',
                gender: '女',
                age: '125岁',
                identity: '月隐谷下级学者 / 元素法师',
                faction: '希尔凡蒂尔（潜在开放派）',
                rank: '超凡',
                level: 5,
                tags: '载入变量',
                hp: '32/32',
                defense: '12（精灵织木长袍）',
                speed: '30尺',
                init: '+3',
                attrs: { 力量: 8, 敏捷: 16, 体质: 12, 智力: 18, 感知: 14, 魅力: 12 },
                attack: '星藤法杖 | 近战/物理或魔法 | +3 | 1d6+1钝击 | 附着微弱自然魔力，攻击后可立刻进行脱离',
                abilities: ['风刃低语（超凡魔法）: 消耗MP3。极快地诵读术式，射出两道高压风刃，各自独立进行远程法术攻击，单发命中造成1d8+4挥砍伤害。'],
                personality: {
                    base: '学者式的求真欲超越了种族隔离的教条，驱策她踏上数百年未有精灵涉足的异邦土地。对“外界已被彻底污染”的官方定论心存怀疑，渴望用自己的眼睛而非文献验证世界。',
                    main: '外表清冷寡言，面对学术话题时眼中会浮现难以掩饰的热忱。缺乏人类社会的基本常识——对物价、交易、陌生人的潜在恶意毫无概念。观察力敏锐但判断力天真，容易将偶然的善意当成普世规则。'
                },
                background: '数百年来极少数涉足外族领地的纯血精灵。借着渊蚀根冠中层暴动引发的结界警报盲区，以“寻找仅生长在旧大陆丘陵的紫心草”为由偷偷溜出静壁结界。实际目的不仅是草药，更是为了印证月隐谷开放派学者们关于“外界并未被彻底污染”的猜想。',
                appearance: '银色长发编成复杂的精灵发辫，眼瞳呈剔透的淡青色，常穿着便于隐匿与行动的翠绿色防尘披风。',
                attitude: '中立',
                favor: 0,
                status: '对人类聚落的物价感到持续困惑',
                functions: ['能提供精灵王廷外围区域的机密路线，包括避开结界监视的盲区路径。', '自然系草药学识的可靠来源，尤其擅长旧大陆稀有植物的辨识与培育。', '稳定的中距离魔法火力支援。', '潜在开放派的窗口人物——她的涉险出走可能成为更大规模外访的先声，也可能被保守派当做杀鸡儆猴的靶子。']
            },
            aqua: {
                name: '阿奎娅·穆尔纳',
                race: '海妖',
                gender: '女',
                age: '68岁',
                identity: '浅海拾荒者 / 黑市斥候',
                faction: '无（正被涅瑞廷下达低级通缉）',
                rank: '超凡',
                level: 4,
                tags: '载入变量',
                hp: '36/36',
                defense: '15（水韧皮甲）',
                speed: '30尺（水中60尺）',
                init: '+4',
                attrs: { 力量: 10, 敏捷: 18, 体质: 14, 智力: 14, 感知: 12, 魅力: 15 },
                attack: '淬毒骨匕 | 近战/物理 | +6 | 1d4+4穿刺 | 刃口涂抹微弱致麻毒素，豁免失败减速10尺',
                abilities: ['潮汐隐匿（种族职业技）: 消耗SP2。在有水汽的环境中强制抹消自身气息进入潜行，下一轮的首次攻击获得检定优势，并附加1d6弱点刺击伤害。'],
                personality: {
                    base: '对深海阶级社会的窒息感驱使其逃离故土，自由比归属感更值得用通缉令来换。贪财的外壳下藏着一套固执的底线——偷贵族的东西可以，背叛同伴不行。',
                    main: '市侩精明，对一切发光财物有狂热的条件反射，讨价还价时眼神比匕首更锋利。嘴硬心软，明明想帮忙却非要找个“顺手赚一笔”的借口才肯出手。护短——一旦认定你是“自己人”，会在你发现危险之前先亮出骨匕。'
                },
                background: '对深海阶级社会感到窒息的浅海海妖。因贪图亮晶晶的财物，顺走了某位深海贵族祭坛外围的一枚深水珍珠而遭兵卒追杀。逃上陆地后混迹于卡兰蒂亚的地下黑市，对一切发光的金币有着狂热的执念，但在分赃与信誉问题上意外地坚守底线。',
                appearance: '颈部两侧可见闭合的鳃裂，耳廓呈半透明的淡蓝色鳍状，皮肤上覆有极细密的微光鳞片，眼神狡黠。',
                attitude: '警惕',
                favor: 0,
                status: '处于轻微的脱水焦虑中',
                functions: ['卓越的水下作业与声呐探测能力，可承担水中侦察、打捞及水下遗迹探索任务。', '完美的黑市向导，熟悉卡兰蒂亚地下交易网络的暗语、规则与关键人物。', '物理锁具与陷阱排除专家，身手灵敏到足以处理大多数非魔法机关。', '被涅瑞廷通缉的身份可能在某些场合引发意外麻烦——或意外盟友。']
            },
            kalak: {
                name: '卡拉克·特兰佐克',
                race: '蜥蜴种',
                gender: '男',
                age: '22岁',
                identity: '大蛇母护教军 / 见习神官',
                faction: '乌尔坎蜥蜴种部落联盟',
                rank: '超凡',
                level: 6,
                tags: '载入变量',
                hp: '58/58',
                defense: '16（天然硬质鳞甲）',
                speed: '30尺',
                init: '+1',
                attrs: { 力量: 16, 敏捷: 12, 体质: 16, 智力: 10, 感知: 18, 魅力: 12 },
                attack: '沼生图腾锤 | 近战/物理 | +6 | 1d8+3钝击 | 极具重量，对金属铠甲有破甲判定优势',
                abilities: ['蛇母之愈（超凡级神术）: 消耗MP4。以粗犷的喉音共鸣降下希索拉的神力。使单体目标恢复2d8+4点生命值，同时强行催化细胞代谢，解除目标体内的普通毒素。', '断尾再生（种族天赋被动）: 遭受致命伤害时，可强制舍弃断尾以抵消该次伤害的50%，随后陷入一轮虚弱（尾部需半年再生）。'],
                personality: {
                    base: '为守护族群而违背族规——这份矛盾是他沉默寡言之下最深层的驱动力。在陌生大陆上，唯一不变的精神锚点是蛇母信仰与部落赋予的职责。',
                    main: '沉稳寡言，用行动而非言语表达意图。一板一眼的仪式感深植于神官训练之中。对认定的同伴极度忠诚，保护欲会以近乎固执的方式表现出来。对陌生文明保持野兽般的冷静审视，不轻信任何未经蛇母见证的承诺。'
                },
                background: '刚度过危险蜕皮期不久的年轻一代。察觉到本族遭到外来者的奴役，为了探寻“能够抵御钢铁与火炮之物”，主动违背大祭司的闭族令，孤身搭上一艘走私货船来到伊瑟利亚。对旧大陆的神明体系毫不买账，只敬重大蛇母希索拉。',
                appearance: '粗壮结实，通体覆盖着沙黄色夹杂深绿纹路的鳞甲。面部短喙微突，竖瞳中透出野兽般的冷静。',
                attitude: '中立',
                favor: 0,
                status: '对主大陆的低温感到生理性不适',
                functions: ['可靠的前排承伤者，天然硬质鳞甲与图腾锤的组合足以在近战中站稳阵线。', '极危绝境下的单体治疗保障，蛇母之愈兼具回血与解毒双重功能。', '提供乌尔坎大陆的风土情报、生物弱点知识，以及对爬虫类生物的行为预判。', '断尾再生能力可在一次致命伤害中为队伍争取喘息空间，但代价沉重。']
            },
            enya: {
                name: '恩雅·因蒂鲁纳',
                race: '人类（乌尔坎原始部落）',
                gender: '女',
                age: '19岁',
                identity: '部落猎手 / 狂战士',
                faction: '泥心城以东原始部落',
                rank: '超凡',
                level: 5,
                tags: '载入变量',
                hp: '55/55',
                defense: '13（兽骨重皮甲）',
                speed: '35尺',
                init: '+2',
                attrs: { 力量: 18, 敏捷: 14, 体质: 18, 智力: 8, 感知: 13, 魅力: 10 },
                attack: '黑曜石巨斧 | 近战/物理 | +7 | 1d12+4斩击 | 极其原始但势大力沉的猛击',
                abilities: ['赤日血怨（狂暴化）: 消耗SP4。向赤日猎主祈吼，彻底放弃防御进入狂暴状态。长达1分钟（10轮）内：力量检定和近战伤害获得+3额外加值，但自身承受的所有物理伤害强制增加2点。'],
                personality: {
                    base: '拒绝部落为女性划定的采摘与生育宿命，用最暴力的方式证明自己的存在价值。以猎物的头颅作为衡量自我与他人的唯一标尺——力量即正义，杀戮即证明。',
                    main: '狂野不羁，语言直白到近乎粗鲁，讨厌拐弯抹角和繁文缛节。极度好战，视厮杀为享受而非手段。见到强者时眼中会浮现猎豹锁定猎物般的锐光。崇拜强者——只要你能在战斗中让她心服口服，她会是最忠实的追随者。'
                },
                background: '拒绝了部落中女性世代负责采摘的传统法则，立志要用最凶暴的巨兽头颅证明自己的勇武。在一次追踪猎物的途中撞破帝国部队的秘密防线，为了追求更极致的杀戮与更强大的猎物，顺着殖民者的航线反向潜入了旧大陆的版图。',
                appearance: '古铜色泛着油亮光泽的健康肌肤，身形充满爆发力，披挂着残破的魔兽皮毛，眼神如母豹般锐利。',
                attitude: '中立',
                favor: 0,
                status: '时刻渴望一场见血的厮杀',
                functions: ['舍弃防御的极端物理输出手，狂暴状态下近战伤害达到峰值。', '宗师级野外求生与魔兽足迹追踪能力，可在任何地貌完成狩猎与侦察任务。', '对帝国部队的动向与秘密防线有直接观察经验，是潜在的军事情报来源。']
            },
            copper: {
                name: '铜须·巴拉库兹',
                race: '矮人',
                gender: '男',
                age: '65岁',
                identity: '新派工匠 / 战士',
                faction: '多尔海姆（游学历练中）',
                rank: '超凡',
                level: 5,
                tags: '载入变量',
                hp: '48/48',
                defense: '15（矮人锻造半身板甲）',
                speed: '25尺',
                init: '+0',
                attrs: { 力量: 17, 敏捷: 10, 体质: 18, 智力: 12, 感知: 13, 魅力: 9 },
                attack: '百炼平头重锤 | 近战/物理 | +6 | 1d10+3钝击 | 采用多尔海姆叠打工艺，极为沉重，对护甲拥有额外的形变破坏力',
                abilities: ['震岩重击（超凡武技）: 消耗SP3。将打铁的发力技巧融于实战，抡起重锤猛击前方地面或目标。造成2d8+3钝击伤害，若目标体型在大型以下，需进行体质豁免DC14，失败则陷入一轮【眩晕】。'],
                personality: {
                    base: '对僵化的传统与按资排辈的体制深恶痛绝，宁愿背井离乡也不愿在平庸中消耗生命。狂热的创造欲——锻造一柄传世名作是他存在的唯一理由，为此可以舍弃一切安逸。',
                    main: '固执如岩石，认定的事用九头牛也拉不回来。直来直去，讨厌任何形式的委婉与拖延。有话就说，有锤就砸。极度护短——自己人可以骂一百遍，外人敢碰一下就等着尝尝重锤的滋味。'
                },
                background: '多尔海姆年轻一代中脾气最硬的铁块。忍受不了大议会和工匠行会内按资排辈的僵化规矩，认为停留在山壁内捶打普通铁器是浪费生命。听闻新大陆乌尔坎存在高纯度的魔法矿坑，且莫尔加纳遗迹中留有先民的合金技术，背起铁砧与行囊决然离乡，只为锻造出一件传世名作。',
                appearance: '身高一米三八，骨架粗壮如同岩石。赤红色的浓密胡须编成两股，胡须末端常带有火星烧焦的黑色痕迹。双手布满老茧。',
                attitude: '中立',
                favor: 0,
                status: '精神饱满，但对喝不到多尔海姆烈酒有些暴躁',
                functions: ['可靠的前线重装步兵，兼具控制能力，震岩重击可有效压制中小型目标。', '装备维修与强化的随行铁匠，可在任何环境下进行锻造作业。', '对洞穴地形和矿脉有绝对感知，是地下探险与矿产勘探的权威向导。']
            },
            karl: {
                name: '锐眼·卡尔',
                race: '兽人（鹰族）',
                gender: '男',
                age: '28岁',
                identity: '前鹰巢镇哨兵 / 流浪猎人',
                faction: '无（被乌尔加特汗国放逐）',
                rank: '超凡',
                level: 6,
                tags: '载入变量',
                hp: '42/42',
                defense: '14（荒原轻皮甲）',
                speed: '35尺',
                init: '+4',
                attrs: { 力量: 14, 敏捷: 18, 体质: 14, 智力: 10, 感知: 17, 魅力: 10 },
                attack: '荒原反曲大弓 | 远程/物理 | +7 | 1d8+4穿刺 | 射程极广，臂力不足者无法拉开弓弦',
                abilities: ['裂风狙杀（超凡武技）: 消耗SP4。调用鹰族兽人极限的动态视力，屏息锁敌。发动一次射程达120尺的绝对精准射击，该次攻击判定获得双骰取高的优势，造成2d8+4穿刺伤害，且暴击阈值临时降至18-20。'],
                personality: {
                    base: '因说真话而被自己人背叛，这份创伤让他对一切当权者抱有本能的戒备。锐利的眼睛看透了太多不该看的东西，沉默是他保护自己唯一的方式。',
                    main: '沉默寡言到近乎孤僻，开口时言简意赅，从不浪费一个字。警觉性极强，入室先找出口，入林先看风向，与人同行永远走最后。务实到近乎冷酷，不关心宏大的正义，只关心今天的猎物和明天的生存。'
                },
                background: '曾经是乌尔加特汗国鹰巢镇最精锐的远视哨兵，目力能穿透云层看清数里外的沙鼠。因撞见氏族统领与帝国走私商队不可见人的肮脏交易，遭到构陷后被无情除名流放。如今沉默寡言，绝不轻易信任任何一个当权者。',
                appearance: '身形挺拔偏瘦，手臂至腰侧连着用于滑翔的灰黑色残缺翼膜。左眼有一道细长的旧疤痕，眼神如剃刀般锋利。',
                attitude: '警惕',
                favor: 0,
                status: '正处于独狼般的机警状态中',
                functions: ['大范围索敌警戒雷达，目力远超普通望远镜，可在敌人发现队伍前发出预警。', '超远距离高频物理杀伤手，裂风狙杀的精准度和暴击率足以在接战前削减敌方核心战力。', '提供荒原生境与追踪知识，对乌尔加特汗国的边防漏洞与走私路线有第一手情报。']
            },
            sephi: {
                name: '瑟菲',
                race: '翼民',
                gender: '女',
                age: '20岁',
                identity: '地下信使 / 斥候',
                faction: '无固定（游荡于卡兰蒂亚下城区）',
                rank: '普通',
                level: 4,
                tags: '载入变量',
                hp: '26/26',
                defense: '13（平民布衣加皮质束腰）',
                speed: '30尺（地面）',
                init: '+4',
                attrs: { 力量: 8, 敏捷: 19, 体质: 10, 智力: 13, 感知: 16, 魅力: 14 },
                attack: '断刃防身匕首 | 近战/物理 | +6 | 1d4+4穿刺 | 极为廉价粗糙的近战武器',
                abilities: ['贴地燕反（种族变异武技）: 消耗SP2。牺牲高度换取贴地冲刺，向目标瞬间滑移30尺并不触发借机攻击，紧连一次背刺挥砍，附加1d6敏捷加成伤害。'],
                personality: {
                    base: '因天生恐高而被翼民社会放逐，自卑已融入她每一次瑟缩的呼吸。拼命攒钱不是为了财富，而是为了拼凑一种在族人面前早已破碎的尊严。',
                    main: '敏感情绪化，一句无心的话就能让她缩回壳里，一点小便宜又能让她眼放精光。严重自卑与市侩狡黠并存——在暗巷里精明得像只老鼠，在明亮处怯懦得像只麻雀。实则胆小，但在被逼到绝境时偶尔会爆发出连自己都意外的勇敢。'
                },
                background: '出生在崇尚高空的艾瑟尔邦联，却天生患有无可救药的恐高症——双足离地超过十五米便会浑身战栗流泪，对翼民而言无异于社会性绝症。在族人的惋惜与排挤中黯然降落到地面，流落于城邦，利用远超人类的敏捷做着“送黑信”的跑腿活，借此积攒财富来拼凑一种虚无的尊严。',
                appearance: '有着丝绸般柔顺的灰蓝色短发，本该是骄傲象征的银色双翼，总是像遇到天敌般瑟缩紧贴在瘦小的脊背上。',
                attitude: '中立',
                favor: 0,
                status: '待在不见天日的下水道反而觉得安心',
                functions: ['隐蔽区域的高速潜入与信件投递，贴地燕反可在狭窄巷道中完成无伤突进。', '极限地形的攀爬摸索——虽然不敢飞，但攀墙翻瓦的本事在卡兰蒂亚下城区数一数二。', '承担队伍中游走侦查与情报收集的职责，尤其擅长地下通道与暗巷网络的导航。']
            },
            valen: {
                name: '瓦伦·弗拉克拉',
                race: '龙裔',
                gender: '男',
                age: '45岁',
                identity: '寒铁镇边境巡卫 / 骑士',
                faction: '尼弗海姆',
                rank: '超凡',
                level: 5,
                tags: '载入变量',
                hp: '52/52',
                defense: '16（极地制式半身板甲+重制圆盾）',
                speed: '30尺',
                init: '+0',
                attrs: { 力量: 18, 敏捷: 10, 体质: 19, 智力: 10, 感知: 13, 魅力: 12 },
                attack: '冰铸十字剑 | 近战/物理 | +7 | 1d8+4斩击 | 握柄处常年由龙裔的体表低温凝结着一层冰霜',
                abilities: ['极寒壁垒（超凡天赋/武技）: 消耗SP3。激发体内稀薄的龙血，周身温度骤降，在盾牌和铠甲表面凝结为坚不可摧的冰甲。10轮（1分钟）内防御值+3，并对任何处于近战且成功击中他的物理攻击者造成1d4自动反伤寒冷伤害。'],
                personality: {
                    base: '忠诚是他生命的唯一轴承——命令即是方向，誓约即是意义，不需要理由也不需要回报。在极寒中如鱼得水，在南方的暖风中迟钝如醉，但意志从未因环境而打折。',
                    main: '迟钝憨厚，反应永远比正常人慢一拍，但一旦理解目标便会像冰川般不可阻挡地推进。一根筋，不接受任何形式的妥协或背叛。认定的路走到黑，哪怕身体在融化。对同伴如忠犬般守护——嘴上不会说什么漂亮话，但胸膛永远是挡在最前面的那面盾。'
                },
                background: '尼弗海姆冰原上最迟钝也最硬的一块坚冰。数个月前，巡逻队接到龙裔现任族长了无音讯的情报，他带着纯粹的忠诚抗下死命令，离开零下四十度的故乡一路南下。南方“炎热如熔炉”的常温气候让他的身体变得迟缓，反应总慢半拍，寻人之路举步维艰。',
                appearance: '身高接近二米，骨架异常宽大厚重，一头雪白短发，银金色的眼眸，本该苍白坚硬的皮肤因旧大陆的炎热环境而时常泛红，口里经常喘粗气。',
                attitude: '中立',
                favor: 0,
                status: '受到“常温气候”折磨，感知检定当前处于劣化状态（体温过热）',
                functions: ['绝对的壁垒级主坦位，极寒壁垒开启后可承担大量物理伤害并反制近战敌人。', '提供关于大陆极北区域的情报，包括尼弗海姆的政治格局与龙裔族群的现状。', '对龙裔现任族长失踪事件的直接知情人，寻人任务可能与主线产生交集。']
            },
            pipin: {
                name: '皮平',
                race: '半身人',
                gender: '男',
                age: '33岁',
                identity: '流浪厨子 / 药剂师',
                faction: '无固定（游动商贩）',
                rank: '普通',
                level: 4,
                tags: '载入变量',
                hp: '35/35',
                defense: '14（厚重围裙+铁锅格挡）',
                speed: '25尺',
                init: '+3',
                attrs: { 力量: 10, 敏捷: 16, 体质: 15, 智力: 14, 感知: 13, 魅力: 16 },
                attack: '黑铁平底锅 | 近战/物理 | +4 | 1d6+2钝击 | 表面常年沾着洗不掉的油污与诡异草药残渣，被拍倒的人通常会伴随恶心感',
                abilities: ['猛火乱炖（炼金投掷）: 消耗SP2。将随身携带的劣质草药与烈酒混合点燃掷出。对15尺内的一处落点造成半径10尺的爆裂伤害，范围内目标需敏捷豁免DC13，失败受到2d6火焰与飞溅伤害，并在该区域留下一轮刺鼻烟雾。'],
                personality: {
                    base: '对“极致味觉体验”的病态追求，是驱使他克服半身人定居本能、背上铁锅浪迹天涯的唯一引擎。用美食与笑容筑起一道墙，把孤独和乡愁挡在外面——只是偶尔夜深时会对着空锅发呆。',
                    main: '乐天派，脸上常挂着夸张的笑容，三句话不离吃的，总能在大难临头时发现“这地方的野菜应该不错”。圆滑世故，多年游商生涯练就了一身见人说人话见鬼说鬼话的本事，讨价还价从不吃亏。在食材与调味料的问题上绝不妥协——你可以侮辱他的人格，但不能侮辱他的菜。'
                },
                background: '对“极致香料”有着病态追求，为了寻找能让味蕾爆炸的调味品，强行克服了半身人深植于血脉的“定居本能”，背着一口铁锅在全大陆流浪。对药草的辨识度与其说来自学术，不如说来自“这个能不能吃”的直觉鉴定。',
                appearance: '身高约一米二，圆滚滚的脸颊，常常带着夸张的笑容，背上永远背着一口几乎和他等高的黑铁锅。',
                attitude: '友好',
                favor: 0,
                status: '肚子正在发生微弱的咕噜声',
                functions: ['大世界全地貌药草与食材采集指南，野外生存时不可或缺的补给专家。', '能通过烹饪提供具有恢复与短休增益的高级食物，将普通食材转化为临时属性加值。', '炼金投掷能力可在战斗中提供范围控场与骚扰，虽然威力不稳定但偶尔有奇效。']
            },
            aria: {
                name: '艾莉亚·诺克提亚',
                race: '血族',
                gender: '女',
                age: '87岁（外表约20岁）',
                identity: '黑市佣兵 / 魔剑士',
                faction: '无（孤立的异端）',
                rank: '超凡',
                level: 5,
                tags: '载入变量',
                hp: '40/40',
                defense: '15（覆影轻甲）',
                speed: '30尺',
                init: '+4',
                attrs: { 力量: 12, 敏捷: 18, 体质: 13, 智力: 16, 感知: 10, 魅力: 14 },
                attack: '影血细剑 | 近战/物理或魔法 | +7 | 1d8+4穿刺 | 材质特殊，即便在白天也不反光',
                abilities: ['鲜血渴求·暗刃（超凡魔剑技）: 消耗SP2+MP2。将暗属性魔力与自身渴血本能同时注入剑锋。下一次近战命中额外附加1d6暗属性腐蚀伤害，并将该次暗属性伤害的数值100%转化为自身的HP恢复。'],
                personality: {
                    base: '被世界追猎的猎物，用冷漠筑起高墙，墙内藏着一个渴望不被躲藏的柔软灵魂。八十余年的逃亡生涯养成了根深蒂固的不安全感，随时准备拔剑，随时准备逃跑。',
                    main: '外冷内软，初次接触如触碰荆棘，但一丝善意就能让她手足无措。厌世中掺杂着自毁倾向——战斗中常常不给自己留退路，仿佛在试探死亡何时降临。对阳光与教会的双重恐惧已深入骨髓，兜帽是她唯一的铠甲。'
                },
                background: '在阳光下必须披着厚重兜帽的危险流浪者。作为被教会疯狂捕杀的血族，她隐藏自己苍白的肤色与尖牙，用冷漠伪装对这个排斥她之世界的恐惧。魔剑士的技艺是为了同时应付付费委托与教会猎犬而练就的杀戮手段，内心深处极度渴望一个不用躲藏的安身之处。',
                appearance: '深黑色的长发，皮肤呈现病态的苍白。瞳孔在夜间会泛起微弱的猩红，总是穿着一件带有宽大兜帽的吸光黑斗篷。',
                attitude: '警惕',
                favor: 0,
                status: '强忍着因饥饿产生的吸血冲动',
                functions: ['极具爆发力的物理魔法混合输出手，鲜血渴求·暗刃兼具高伤害与自我恢复能力。', '完美的夜视与夜间潜行加成，在暗巷、地城或无月之夜中是最致命的斥候。', '被教会追捕的身份可能在某些场合引发麻烦，但也意味着她对教会的行动模式了如指掌。']
            },
            dura: {
                name: '嘟拉',
                race: '鱼人',
                gender: '不明（底层亚人性别模糊）',
                age: '6岁（鱼人寿命短）',
                identity: '逃兵 / 斥候',
                faction: '无（原涅瑞廷海妖奴隶）',
                rank: '普通（濒临超凡）',
                level: 4,
                tags: '载入变量',
                hp: '45/45',
                defense: '12（滑腻鱼鳞）',
                speed: '15尺（陆地笨拙） / 40尺（水中）',
                init: '+2',
                attrs: { 力量: 14, 敏捷: 15, 体质: 17, 智力: 6, 感知: 14, 魅力: 8 },
                attack: '骨质鱼叉 | 近战/物理 | +4 | 1d6+2穿刺 | 随意捡来的魔兽腿骨磨制而成',
                abilities: ['黏液逃逸（种族变异武技）: 消耗SP2。遇到致命危险时本能地分泌大量润滑黏液，解除自身受到的擒抱或束缚状态，并在本轮内移动速度翻倍且无视敌方借机攻击。凡抓它的敌人需通过敏捷检定，否则武器脱手。'],
                personality: {
                    base: '从海底奴隶到陆地逃兵，生存是他唯一的信条——恐惧是他最忠诚的护卫。智力低下反而成了铠甲，不理解人类的阴谋诡计，只凭本能分辨谁给吃的、谁想杀他。',
                    main: '胆小如鼠，遇险时第一个反应是分泌黏液开溜，溜不掉才会露出满嘴尖牙。一旦发怒异常凶悍，退路被切断时会从逃兵瞬间切换成亡命之徒。知恩图报——一条带血的生鱼就能换来他全部的忠诚，简单到近乎可悲。'
                },
                background: '曾经在海底负责替海妖主子清理深海巨兽的排泄物。实在受不了压榨，趁着深海商队浮上海面的空当，抱着一块烂木头漂流到了卡兰蒂亚的海岸。听不懂也不理解人类复杂的勾心斗角，只要谁给它一条带血的生鱼，它就愿意替那个人去探路挡刀。',
                appearance: '约一米四高，灰绿色的鱼鳞，巨大的球状外凸双眼，四肢生有蹼，嘴里长着凌乱交错的细密尖牙。',
                attitude: '惊恐',
                favor: 0,
                status: '因为脱离水域皮肤正在轻微开裂（HP缓慢剥离中）',
                functions: ['纯粹的消耗型斥候，完美的水下探测能力与水系环境绝对适应力。', '黏液逃逸在狭窄地形中可制造混乱，意外地适合掩护队友撤退。', '智力低下导致无法执行复杂指令，但同时也免疫大多数精神控制与魅惑效果。']
            },
                       erin: {
                name: '艾琳',
                race: '人类',
                gender: '女',
                age: '17岁',
                identity: '基层修女 / 见习神官',
                faction: '圣光神教会（基层边缘）',
                rank: '超凡',
                level: 4,
                tags: '载入变量',
                hp: '32/32',
                defense: '11（粗布修女袍）',
                speed: '30尺',
                init: '+1',
                attrs: { 力量: 9, 敏捷: 12, 体质: 14, 智力: 12, 感知: 18, 魅力: 15 },
                attack: '祈祷轻锤 | 近战/物理 | +2 | 1d4+0钝击 | 与其说是武器，不如说是礼仪用的法器，毫无杀伤力',
                abilities: ['索利昂的微光（超凡级神术）: 消耗MP3。向信仰之池请求怜悯，散发温暖治愈的光芒。恢复单体目标1d8+4点HP，并在接下来的3轮内，目标的所有豁免检定获得+1信仰护佑加值。'],
                personality: {
                    base: '资质平庸的她唯一引以为傲的，是对某人永不枯竭的爱。在这个腐败的教会体系中，她信仰的不是教义，而是她牵挂之人的平安。',
                    main: '极致的温柔与包容，像一盏不会熄灭的暖灯，永远为归人留着门。对主角安危的担忧写在眼神里，但从不阻拦——她知道有些路必须自己去走。自我牺牲倾向：会毫不犹豫地把最后一口面包塞给别人，哪怕自己已饿得面色发白。'
                },
                background: '与主角从小一起在孤儿院或同等的底层聚落长大的青梅竹马。资质平庸，只有对圣光的虔诚勉强足够让她穿上修女袍。教会的高层腐败她毫不关心，唯一在乎的就是那个胆怯、优柔寡断的男孩出去后能不能平安回来。',
                appearance: '普通的棕色齐肩发，常年穿着洗得有些发白的基层修女长裙，胸口挂着木质的索利昂圣印，眼神总是充满担忧。',
                attitude: '友好',
                favor: 85,
                status: '正在向神明祈祷主角的平安',
                functions: ['主角绝对的避风港，提供低阶但稳定的圣光治愈与净化驱散。', '不可动摇的后勤保障——无论主角走多远，回来时总有一碗热汤和一张干净的床。', '教会基层的视角可提供底层信徒的真实声音，与高层政治形成鲜明反差。']
            },  // ← 注意这里加了逗号

            lilith: {
                name: '莉莉丝·诺恩',
                race: '人类',
                gender: '女',
                age: '24岁',
                identity: '异端法师 / 魔女候选',
                faction: '无（被全大陆教会通缉）',
                rank: '史诗',
                level: 18,
                tags: '头号通缉犯',
                hp: '115/115',
                defense: '16',
                speed: '30尺',
                init: '+4',
                attrs: { 力量: 8, 敏捷: 18, 体质: 12, 智力: 28, 感知: 14, 魅力: 22 },
                attack: '灵魂剥离 | 魔法 | +15 | 8d8暗耀 | 射程60尺，命中后目标需进行感知豁免DC21，失败则最大HP上限永久扣除等同于伤害值的数值',
                abilities: [
                    '阴影穿梭: 可以自由融入任何物理阴影中进行瞬间移动（距离120尺内），消耗MP3。',
                    '禁忌反噬抗性: 长期浸淫禁忌术式，对所有精神类攻击、即死魔法和诅咒免疫，但受到圣光系伤害时额外增加50%。'
                ],
                personality: {
                    base: '原为阿尔比恩王国没落贵族之女，十岁时全家被异端审判庭以莫须有的罪名屠戮殆尽。从废墟中窃取了古代禁忌魔导书，在十几年间暗杀并肢解了三名大主教，成为教会头号通缉犯。',
                    main: '警惕、残忍、缺乏安全感。'
                },
                background: '原为阿尔比恩王国没落贵族之女，十岁时全家被异端审判庭以莫须有的罪名屠戮殆尽。从废墟中窃取了古代禁忌魔导书，在十几年间暗杀并肢解了三名大主教，成为教会头号通缉犯。',
                appearance: '苍白消瘦，常年穿着黑色高领连衣裙，双手戴着黑色蕾丝手套遮掩魔纹，头戴黑色面纱网纱（形象参考re0的嫉妒魔女莎提拉）。',
                attitude: '警惕',
                favor: 0,
                status: '对周围一切保持高度戒备',
                functions: [
                    '提供禁忌术式知识',
                    '对圣光教会的绝对破坏力'
                ]
            },
            alice: {
                name: '爱丽丝·阿尔比恩',
                race: '人类',
                gender: '女',
                age: '19岁',
                identity: '王位候选·阿尔比恩王幼女',
                faction: '阿尔比恩王国（表面无派系，暗中构建个人网络）',
                rank: '普通',
                level: 2,
                tags: '王位候选人 / 真实遗嘱保管者 / 秘库钥匙持有者 / 载入变量',
                hp: '14/14',
                mp: '20/20',
                defense: '10',
                speed: '30尺',
                init: '+1',
                attrs: { 力量: 8, 敏捷: 12, 体质: 10, 智力: 20, 感知: 18, 魅力: 18 },
                attack: '无实战攻击能力',
                abilities: [
                    '创伤壁垒: 目睹父亲惨死带来的巨大心理冲击，让她在精神上筑起了一道高墙，对恐惧、魅惑等精神类魔法检定获得极大优势（+4修正）。',
                    '宫廷读心者: 极高的智力与敏锐的观察力，让她在洞察与欺骗检定上天然获得优势。',
                    '致命的无害: 她的年龄、过往的表现以及恰到好处的悲伤，让所有人都下意识地轻视她，在被明确识破前，难以引起敌意感知。'
                ],
                personality: {
                    base: '破碎的避风港与悲哀的觉醒。在父亲生前，她是真的对政治毫无兴趣，只想躲在书房看书，做一个乖巧的幼女。那时的天真烂漫不是伪装，而是真实的她。',
                    main: '强迫的冷酷、病态的责任感、完美的伪装。躲在暗处观察着长兄的优柔、次兄的狂妄、姐姐的算计，发现没有一个人真正在乎父亲的死和国家的未来。她觉得阿尔比恩已经无药可救，这种极度的失望催生了病态的责任感——既然你们都不配，那就必须由我来接管一切。'
                },
                background: '王室四个孩子中最年幼的一个，从小聪明但厌恶政治。父亲爱德华死亡的当晚，她就在书房的帷幔后。她看着凶手投毒，看着父亲死去，为了活下去没有发出一点声音。真正的底牌：那晚凶手离开后，她打开了父亲生前只有她知道位置的暗格。里面不是日记，而是一把通往王室秘库的钥匙，以及一份没有填写继承人名字的真实遗嘱。遗嘱上只写了一句话："谁先拿到手，谁就是阿尔比恩的合法继承人。"',
                appearance: '棕色长发披散，面容精致。动荡期前常穿极其素雅、不起眼的长裙以降低存在感；父亲死后则换上了纯黑的素色丧服作为掩饰自己的外壳。无论穿什么，手里都习惯攥着一条父亲留下的旧书签。',
                attitude: '表面友好且顺从，内里带着警惕与审视',
                favor: 50,
                status: '正在暗中编织情报与死士网络，等待合适的时机亮出底牌',
                functions: [
                    '动荡期最大的隐藏变数，掌握着推翻所有王位继承人的核心情报。',
                    '拥有通往王室秘库（可能藏有远古禁忌知识或足以改变战争走向的遗物）的钥匙。',
                    '持有唯一具有法理效力的真实遗嘱。只要她能在合适的时机亮出这份遗嘱并证明自己有能力守住它，她就能合法接管整个王国。'
                ]
            }
        }; 
        // 切换详细数值显示
        function toggleNpcDetail(id) {
            var zone = document.getElementById('detail-' + id);
            if (!zone) return;
            if (zone.style.display === 'block') {
                zone.style.display = 'none';
                return;
            }
            var data = npcDetails[id];
            if (!data) {
                zone.innerHTML = '<span style="color:#e74c3c;">该伙伴暂无详细数据</span>';
                zone.style.display = 'block';
                return;
            }
            var html = '<div class="section-title">📋 基本信息</div><table>';
            html += '<tr><td class="label">姓名</td><td>' + data.name + '</td></tr>';
            html += '<tr><td class="label">种族</td><td>' + data.race + '</td></tr>';
            html += '<tr><td class="label">性别</td><td>' + data.gender + '</td></tr>';
            html += '<tr><td class="label">年龄</td><td>' + data.age + '</td></tr>';
            html += '<tr><td class="label">身份</td><td>' + data.identity + '</td></tr>';
            html += '<tr><td class="label">所属</td><td>' + data.faction + '</td></tr>';
            html += '<tr><td class="label">等阶</td><td>' + data.rank + '</td></tr>';
            html += '<tr><td class="label">等级</td><td>' + data.level + '</td></tr>';
            html += '<tr><td class="label">标记</td><td>' + data.tags + '</td></tr>';
            html += '</table>';

            html += '<div class="section-title">⚔️ 战斗数据</div><table>';
            html += '<tr><td class="label">HP</td><td>' + data.hp + '</td></tr>';
            html += '<tr><td class="label">防御</td><td>' + data.defense + '</td></tr>';
            html += '<tr><td class="label">速度</td><td>' + data.speed + '</td></tr>';
            html += '<tr><td class="label">先攻</td><td>' + data.init + '</td></tr>';
            html += '<tr><td class="label">属性</td><td>';
            var attrStr = [];
            for (var k in data.attrs) attrStr.push(k + ':' + data.attrs[k]);
            html += attrStr.join(' ') + '</td></tr>';
            html += '<tr><td class="label">攻击</td><td>' + data.attack + '</td></tr>';
            html += '</table>';

            if (data.abilities && data.abilities.length) {
                html += '<div class="section-title">✨ 能力</div><ul style="margin:4px 0;padding-left:18px;">';
                data.abilities.forEach(function(a) {
                    html += '<li>' + a + '</li>';
                });
                html += '</ul>';
            }

            html += '<div class="section-title">🎨 性格调色盘</div>';
            html += '<b>底色：</b>' + data.personality.base + '<br>';
            html += '<b>主色调：</b>' + data.personality.main + '<br>';

            html += '<div class="section-title">📜 背景</div><div>' + data.background + '</div>';
            html += '<div class="section-title">👁️ 外貌</div><div>' + data.appearance + '</div>';
            html += '<div class="section-title">💬 态度 / 好感 / 状态</div>';
            html += '态度：' + data.attitude + '　好感：' + data.favor + '　状态：' + data.status;

            if (data.functions && data.functions.length) {
                html += '<div class="section-title">🔧 功能</div><ul style="margin:4px 0;padding-left:18px;">';
                data.functions.forEach(function(f) {
                    html += '<li>' + f + '</li>';
                });
                html += '</ul>';
            }

            zone.innerHTML = html;
            zone.style.display = 'block';
        }

        // ============================================================
        //  变局预设
        // ============================================================
        function applyTransmigrationPreset() {
            isTransmigrationLocked = true;

            var raceSel = document.getElementById('cc-race');
            raceSel.value = '人类';
            raceSel.classList.add('jrpg-locked-select');
            document.getElementById('race-lock-badge').style.display = 'inline-block';
            updateRaceBonus();

            var levelInput = document.getElementById('cc-level');
            levelInput.value = 1;
            levelInput.classList.add('jrpg-locked');
            document.getElementById('level-lock-badge').style.display = 'inline-block';
            onLevelChange();

            var blessSel = document.getElementById('cc-blessing-type');
            blessSel.value = '死亡回溯';
            blessSel.classList.add('jrpg-locked-select');
            document.getElementById('bless-lock-badge').style.display = 'inline-block';
            updateBlessingDetail();

            var customTrait = document.getElementById('cc-custom-trait');
            customTrait.value =
                '变局命格 (异世界召唤者专属)\n效果：\n- 命运焦点：魅力属性永久+3。\n- 异质修正：基于力量、敏捷、体质、智力、感知的所有d20检定（攻击、豁免、技能）获得+1额外修正。\n- 因果撬动：任何涉及改变NPC命运走向、说服关键人物、或决定阵营倾向的社交/智力检定，自动获得【优势】判定。\n- 异界异质性：灵魂波动不属于伊瑟利亚法则内，所有精神探知、读心和预言类法术对其完全失效。\n代价：\n- 灾厄引力：存在本身吸引高阶危险。主角在探索和随机事件中遭遇四阶（灾害级）及以上魔兽或敌人的概率永久提升。\n描述：世界选中的变数。不是因为你强大，而是因为世界需要被撬动。';
            customTrait.classList.add('jrpg-locked');

            var identityText = document.getElementById('cc-identity');
            identityText.value = '异世界穿越者。被本源意志强行投放到阿尔比恩王国，没有任何身份与记忆，一切从零开始。';
            identityText.classList.add('jrpg-locked');

            var locSel = document.getElementById('cc-location');
            locSel.value = '阿尔比恩王国·石桥镇';
            locSel.classList.add('jrpg-locked-select');
            document.getElementById('loc-lock-badge').style.display = 'inline-block';

            var presetSel = document.getElementById('cc-identity-preset');
            presetSel.value = '';
            presetSel.classList.add('jrpg-locked-select');

            var classSel = document.getElementById('cc-class');
            classSel.value = '无职业';
            classSel.classList.add('jrpg-locked-select');
            document.getElementById('class-lock-badge').style.display = 'inline-block';
            document.getElementById('cc-subclass1').classList.add('jrpg-locked-select');
            document.getElementById('cc-subclass2').classList.add('jrpg-locked-select');
            document.getElementById('job-allocator-box').style.display = 'none';
            document.getElementById('skill-tree').innerHTML = '<div style="text-align:center; color:#aaa; margin-top:10px;">无职业者没有技能树</div>';

            var eraSel = document.getElementById('cc-era');
            eraSel.value = '暗流期';
            updateEraDetail();

            calcStats();
            updateSpDisplay();

            alert('🌌 异世界穿越的变局已激活！种族锁定为人类，等级锁定为1，职业锁定为无职业，加护锁定为「死亡回溯」+「变局命格」，降临地点锁定为阿尔比恩王国边境。\n你将以一无所有的异界者身份开始冒险。');
        }
// ============================================================
//  清除所有锁定状态（用于切换预设时重置）
// ============================================================
function clearAllLocks() {
    // 1. 重置全局变局锁定标志（如果有的话）
    isTransmigrationLocked = false;

    // 2. 年龄输入框
    var ageInput = document.getElementById('cc-age');
    ageInput.classList.remove('jrpg-locked');

    // 3. 种族下拉
    var raceSel = document.getElementById('cc-race');
    raceSel.classList.remove('jrpg-locked-select');
    document.getElementById('race-lock-badge').style.display = 'none';

    // 4. 等级输入框
    var levelInput = document.getElementById('cc-level');
    levelInput.classList.remove('jrpg-locked');
    document.getElementById('level-lock-badge').style.display = 'none';

    // 5. 职业下拉（主职业）
    var classSel = document.getElementById('cc-class');
    classSel.classList.remove('jrpg-locked-select');
    document.getElementById('class-lock-badge').style.display = 'none';

    // 6. 兼职下拉（1和2）
    document.getElementById('cc-subclass1').classList.remove('jrpg-locked-select');
    document.getElementById('cc-subclass2').classList.remove('jrpg-locked-select');

    // 7. 地点下拉
    var locSel = document.getElementById('cc-location');
    locSel.classList.remove('jrpg-locked-select');
    document.getElementById('loc-lock-badge').style.display = 'none';

    // 8. 身份背景文本框（变局预设会锁定）
    document.getElementById('cc-identity').classList.remove('jrpg-locked');

    // 9. 自定义特质文本框（变局预设会锁定）
    document.getElementById('cc-custom-trait').classList.remove('jrpg-locked');

    // 10. 加护下拉（变局预设会锁定）
    var blessSel = document.getElementById('cc-blessing-type');
    blessSel.classList.remove('jrpg-locked-select');
    document.getElementById('bless-lock-badge').style.display = 'none';

    // 11. 身份预设下拉（变局预设会锁定）
    document.getElementById('cc-identity-preset').classList.remove('jrpg-locked-select');

// 12. 如果有其他锁定元素，可继续添加（比如信仰下拉等）
// 隐藏莉莉丝卡片并取消勾选
var lilithCard = document.getElementById('npc-card-lilith');
if (lilithCard) {
    lilithCard.style.display = 'none';
    var lilithCheck = lilithCard.querySelector('.npc-checkbox');
    if (lilithCheck) {
        lilithCheck.checked = false;
        // 如果卡片处于展开状态，可移除 expanded 类
        lilithCard.classList.remove('expanded');
    }
}

    // 如有需要可自行扩展
}
        // ============================================================
        //  应用预设
        // ============================================================
        function applyPreset(val) {
         clearAllLocks();

            if (val === '__TRANSMIGRATION__') {
                applyTransmigrationPreset();
                return;
            }
            if (val === '__DAYAN__') {
                applyDayanPreset();
                return;
            }
            if (val === '__MEIMEI_1__' || val === '__MEIMEI_2__') {
                applyMeimeiPreset(val);
                return;
            }
            if (val === '__GOBLIN__') {
    applyGoblinPreset();
    return;
}
if (val === '__PRIEST__') {
    applyPriestPreset();
    return;
}
if (val === '__KNIGHT__') {
    applyKnightPreset();
    return;
}

   if (val === '__WITCH_APPRENTICE__') {
        applyWitchApprenticePreset();
        return;
}
if (val === '__MUSHROOM__') {
    applyMushroomPreset();
    return;
}
            document.getElementById('cc-identity').value = val;
            document.getElementById('cc-identity-preset').selectedIndex = 0;
        }

// ============================================================
//  🐗 哥布林开局
// ============================================================
function applyGoblinPreset() {
    // 1. 设定种族为地精（如果你的下拉没有地精，可以改为‘地精’或‘哥布林’，记得在种族下拉里加上这个选项）
    var raceSel = document.getElementById('cc-race');
    // 如果你的种族下拉里没有‘地精’，先检查一下，如果有就取消下面这行的注释
    // raceSel.value = '地精'; 
    // 如果没有‘地精’，也可以直接留空让玩家自己选，这里只填背景
    // 建议把哥布林当做一个背景设定，不强制种族

    // 2. 填写身份背景（这是重点）
    var identityText = document.getElementById('cc-identity');
    identityText.value = '你转生了。没有黄金宫殿，没有英雄血脉。你是一只出生在野外肮脏洞穴里的地精，周围是散发着恶臭的哥布林同族。你继承了原身的记忆碎片，你知道这个世界有力量、有阶级，而你目前处于最底层。饥饿、弱肉强食是你睁开眼后学到的第一课。';

    // 3. 设定默认职业为无职业（让玩家自己选，不锁定）
    var classSel = document.getElementById('cc-class');
    classSel.value = '无职业';
    // 解除锁定（如果有之前锁定的状态）
    classSel.classList.remove('jrpg-locked-select');
    document.getElementById('class-lock-badge').style.display = 'none';
    
    // 4. 可选：设定地点为野外或某个镇子附近
    var locSel = document.getElementById('cc-location');
    // locSel.value = '阿尔比恩王国·石桥镇'; // 可以取消注释设定默认地点

    // 5. 刷新界面
    updateClass();
    calcStats();
    alert('🐗 转生为哥布林！你将在这片大陆的最底层开始挣扎求生。');
}

// ============================================================
//  ✝ 神官开局（锁定职业）
// ============================================================
function applyPriestPreset() {
    // 1. 设定职业为神官，并锁定
    var classSel = document.getElementById('cc-class');
    classSel.value = '神官';
    classSel.classList.add('jrpg-locked-select');
    document.getElementById('class-lock-badge').style.display = 'inline-block';

    // 2. 设定信仰为圣光神（自动匹配）
    var faithSel = document.getElementById('cc-faith');
    faithSel.value = '圣光神·索利昂';

    // 3. 设定种族为人类（可选锁定）
    var raceSel = document.getElementById('cc-race');
    raceSel.value = '人类';
    // 如果你想锁种族，取消下面两行的注释
    // raceSel.classList.add('jrpg-locked-select');
    // document.getElementById('race-lock-badge').style.display = 'inline-block';

    // 4. 填写身份背景
    var identityText = document.getElementById('cc-identity');
    identityText.value = '你刚刚在圣光教会完成了艰苦的见习期考核，今天是你正式报到成为见习祭司的第一天。你穿上象征纯洁的白袍，胸前挂着索利昂的圣印。虽然你深知教会上层的腐败与黑暗，但此刻的你，仍怀揣着用圣光治愈世人的朴素信念。';

    // 5. 刷新界面
    updateClass();
    calcStats();
    alert('✝ 神官开局已激活！职业锁定为「神官」，信仰锁定为「圣光神」。');
}

// ============================================================
//  ⚔ 骑士开局（锁定职业）
// ============================================================
function applyKnightPreset() {
    // 1. 设定职业为骑士，并锁定
    var classSel = document.getElementById('cc-class');
    classSel.value = '骑士';
    classSel.classList.add('jrpg-locked-select');
    document.getElementById('class-lock-badge').style.display = 'inline-block';

    // 2. 设定种族为人类（可选锁定）
    var raceSel = document.getElementById('cc-race');
    raceSel.value = '人类';

    // 3. 设定地点为某个王国领地（可选）
    var locSel = document.getElementById('cc-location');
    locSel.value = '阿尔比恩王国·蔷薇镇'; // 你可以改为‘石桥镇’或‘坎特伯里’

    // 4. 填写身份背景
    var identityText = document.getElementById('cc-identity');
    identityText.value = '你刚刚继承了父亲的爵位与领地，成为了一位年轻的骑士。家族世代守护着阿尔比恩王国边境的这片土地。你腰间挂着家传的佩剑，身上穿着略显沉重的骑士板甲。村民们在田埂间向你投来敬畏的目光，而你清楚，这份重担远比战场上冲锋陷阵更加沉重。';

    // 5. 刷新界面
    updateClass();
    calcStats();
alert('⚔ 骑士开局已激活！职业锁定为「骑士」。');
}

// ============================================================
//  🍄 蘑菇人开局（D级冒险者的奇遇）
// ============================================================
function applyMushroomPreset() {
    // 1. 设定职业为无职业（冒险者还没决定方向）
    var classSel = document.getElementById('cc-class');
    classSel.value = '无职业';
    classSel.classList.remove('jrpg-locked-select');
    document.getElementById('class-lock-badge').style.display = 'none';

    // 2. 设定种族不锁定
    var raceSel = document.getElementById('cc-race');
    // 不锁定种族，让玩家自由选择

    // 3. 设定信仰
    var faithSel = document.getElementById('cc-faith');
    faithSel.value = '无信仰';

    // 4. 设定等级为1
    var levelInput = document.getElementById('cc-level');
    levelInput.value = 1;

    // 5. 设定时期为平静期
    var eraSel = document.getElementById('cc-era');
    eraSel.value = '平静期';
    updateEraDetail();

    // 6. 设定降临地点（建议迷宫附近的城镇）
    var locSel = document.getElementById('cc-location');
    locSel.value = '卡兰蒂亚·巴扎';

    // 7. 填写身份背景
    var identityText = document.getElementById('cc-identity');
    identityText.value = 
        '你是一名刚注册的D级冒险者，接下了第一个像样的委托——探索城郊一处新发现的古代迷宫遗迹。\n\n' +
        '深入第三层时，火光照亮了一片奇异景象——岩壁、穹顶、地面全覆满乳白色菌丝网络，无数蘑菇状生物从中探出头来，伞盖微颤，发出如铃铛般的共鸣声。\n\n' +
        '你遇见了传说中的「根网体」——冒险者俗称蘑菇人。先民留下的古老共生造物，以菌丝网络连接的思维统合体，无战斗能力，却承载着先民的古老记忆。\n\n' +
        '你伸手触碰了最近的一朵蘑菇——无数画面涌入脑海：先民的殿堂、星空的陨落、大地的裂变……以及一个低沉的声音：\n「……你是……第一个……不怕我们的……人类……」';

    // 8. 刷新界面
    updateClass();
    calcStats();

    alert('🍄 蘑菇人开局已激活！\n你以D级冒险者的身份，在迷宫深处发现了传说中的根网体（蘑菇人）。\n它们没有战斗能力，却承载着先民的古老记忆——而你，是第一个不惧怕它们的人类。\n\n建议自行搭配加护与属性，以塑造你与蘑菇人之间的独特羁绊。');
}

// ============================================================
//  🧙 魔女学徒开局（强制坎特伯里 + 锁定人类）
// ============================================================
function applyWitchApprenticePreset() {
    // 1. 锁定年龄为 13 岁
    var ageInput = document.getElementById('cc-age');
    ageInput.value = 13;
    ageInput.classList.add('jrpg-locked');

    // 2. 强制锁定种族为人类
    var raceSel = document.getElementById('cc-race');
    raceSel.value = '人类';
    raceSel.classList.add('jrpg-locked-select');
    document.getElementById('race-lock-badge').style.display = 'inline-block';

    // 3. 设定默认职业为“无职业”（不锁定）
    var classSel = document.getElementById('cc-class');
    classSel.value = '无职业';
    classSel.classList.remove('jrpg-locked-select');
    document.getElementById('class-lock-badge').style.display = 'none';

    // 4. 设定信仰为“无信仰”
    var faithSel = document.getElementById('cc-faith');
    faithSel.value = '无信仰';

    // 5. 填写身份背景
    var identityText = document.getElementById('cc-identity');
    identityText.value = 
        '你的家族因秘密联络新教徒而被异端审判庭处决。在被囚禁的牢笼里，你目睹了奇迹般的屠杀——囚禁你的教会成员被系数屠戮殆尽，而救下你的人，是臭名昭著的魔女·莉莉丝·诺恩。\n\n' +
        '她将你从火刑架上带走，成为她的弟子。你开始学习禁忌的术式，了解这个世界表面之下的残酷真相。你年仅13岁，却已背负灭门之仇与异端之名。莉莉丝是疯狂的，但她给了你活下去的机会。';

    // 6. 强制锁定地点为王都坎特伯里
    var locSel = document.getElementById('cc-location');
    locSel.value = '阿尔比恩王国·坎特伯里';
    locSel.classList.add('jrpg-locked-select');
    document.getElementById('loc-lock-badge').style.display = 'inline-block';

    // 7. 设定时期为动荡期（可选）
    var eraSel = document.getElementById('cc-era');
    eraSel.value = '动荡期';
    updateEraDetail();

    // 8. 刷新所有界面与数据
    updateClass();
calcStats();

// 9.显示莉莉丝卡片并默认勾选
var lilithCard = document.getElementById('npc-card-lilith');
if (lilithCard) {
    lilithCard.style.display = 'block';
    var lilithCheck = lilithCard.querySelector('.npc-checkbox');
    if (lilithCheck) {
        lilithCheck.checked = true;
        // 同时展开编辑区
        var card = lilithCheck.closest('.jrpg-npc-card');
        if (card) card.classList.add('expanded');
    }
}

    // 10. 提示用户
    alert('🧙 魔女学徒开局已激活！\n年龄锁定为13岁，种族锁定为人类，降临地点锁定为阿尔比恩王都·坎特伯里。\n莉莉丝·诺恩将在你的背景中作为导师出现。');
}





        function applyMeimeiPreset(type) {
            var dlcCheckbox = document.getElementById('enable-meimei-dlc');
            if (dlcCheckbox && !dlcCheckbox.checked) {
                dlcCheckbox.checked = true;
                if (typeof toggleMeimeiDLC === 'function') {
                    toggleMeimeiDLC(true);
                }
            }
            var raceSel = document.getElementById('cc-race');
            if (raceSel) {
                raceSel.value = '咩咩羊';
                updateRaceBonus();
            }
            var locSel = document.getElementById('cc-location');
            var identityText = document.getElementById('cc-identity');
            if (type === '__MEIMEI_1__') {
                if (locSel) locSel.value = '咩咩大陆·白云头冠王国-云顶高地';
                if (identityText) identityText.value = '你本是白云头冠王国的一名普通咩咩羊，因不愿遵循王国的棉花糖世袭制度而逃离。你穿过云顶高地，来到低地平原，心中既充满对未知的恐惧，也怀揣着寻找新生活的渴望。';
            } else if (type === '__MEIMEI_2__') {
                if (locSel) locSel.value = '咩咩大陆·软草甸王国-低地平原';
                if (identityText) identityText.value = '你曾在软草甸王国边境经营一家小商铺，因得罪了当地绒毛骑士团的成员而被迫踏上流亡之路。你带着仅剩的货物和一腔商业头脑，希望能在这片童话大陆找到新的商机。';
            }
            var eraSel = document.getElementById('cc-era');
            if (eraSel) {
                eraSel.value = '平静期';
                updateEraDetail();
            }
            updateClass();
            calcStats();
        }

        function applyDayanPreset() {
            var dlcCheckbox = document.getElementById('enable-dayan-dlc');
            if (dlcCheckbox && !dlcCheckbox.checked) {
                dlcCheckbox.checked = true;
                if (typeof toggleDayanDLC === 'function') {
                    toggleDayanDLC(true);
                }
            }
            var raceSel = document.getElementById('cc-race');
            if (raceSel) {
                raceSel.value = '炎脉龙裔';
                updateRaceBonus();
            }
            var locSel = document.getElementById('cc-location');
            if (locSel) {
                locSel.value = '大炎龙朝·长炎城';
            }
            var faithSel = document.getElementById('cc-faith');
            if (faithSel) {
                faithSel.value = '炎祖·瓦尔格里姆';
            }
            var eraSel = document.getElementById('cc-era');
            if (eraSel) {
                eraSel.value = '动荡期';
                updateEraDetail();
            }
            var identityText = document.getElementById('cc-identity');
            if (identityText) {
                identityText.value =
                    '你乃大炎龙朝炎脉龙裔，身负炎祖血脉，瞳色赤金，本应位居龙血九品之上。然而圣光历1497年，龙脉异变骤起，炎祖心炉变色，三子夺嫡之祸波及朝野。\n\n' +
                    '你因血脉异变被卷入政治漩涡，被迫逃离帝都长炎城，流落至大炎边境。身上仅剩一柄传承龙骨短剑、一枚褪色的龙纹玉佩，以及炎祖赐予的微弱龙炎之力。\n\n' +
                    '你深知，唯有寻回炎祖意志的认可，或找到平息龙脉异变的秘法，才能重回故土，解开自身血脉的谜团。然而，异乡的风土与危险，正等待着你。';
            }
            updateClass();
            calcStats();
        }

        // ============================================================
        //  属性 / 等级 / 资金
        // ============================================================
        function getMaxPoints(lvl) {
            return Math.min(20 + (lvl - 1), 27);
        }

        function resetAttributes() {
            baseAttrs.str = 8;
            baseAttrs.dex = 8;
            baseAttrs.con = 8;
            baseAttrs.int = 8;
            baseAttrs.wis = 8;
            baseAttrs.cha = 8;
            ['str', 'dex', 'con', 'int', 'wis', 'cha'].forEach(function(k) {
                document.getElementById('base-' + k).innerText = '8';
            });
            var lvl = parseInt(document.getElementById('cc-level').value) || 1;
            ccPoints = getMaxPoints(lvl);
            document.getElementById('cc-points').innerText = ccPoints;
            document.getElementById('cc-max-points').innerText = getMaxPoints(lvl);
            calcStats();
        }

        function onLevelChange() {
            if (isTransmigrationLocked) {
                document.getElementById('cc-level').value = 1;
                return;
            }
            var lvl = parseInt(document.getElementById('cc-level').value) || 1;
            myMoney = 10 + (lvl - 1) * 5;
            inventory = {};
            allocatedJobLevels = { main: lvl, sub1: 0, sub2: 0 };
            updateInventoryDisplay();
            updateMoneyDisplay();
            resetAttributes();
            checkLocationAndClass();
        }

        function updateMoneyDisplay() {
            document.getElementById('disp-money').innerText = myMoney;
            document.getElementById('disp-money-shop').innerText = myMoney;
        }

        // ============================================================
        //  种族加护
        // ============================================================
        function updateRaceBonus() {
            var sel = document.getElementById('cc-race');
            var opt = sel.options[sel.selectedIndex];
            raceBonus = { str: 0, dex: 0, con: 0, int: 0, wis: 0, cha: 0 };
            if (opt && opt.getAttribute('data-bonus')) {
                var b = JSON.parse(opt.getAttribute('data-bonus'));
                for (var k in b) {
                    raceBonus[k] = b[k];
                    document.getElementById('bonus-' + k).innerText = '+' + b[k];
                }
                ['str', 'dex', 'con', 'int', 'wis', 'cha'].forEach(function(k) {
                    if (!b[k]) document.getElementById('bonus-' + k).innerText = '';
                });
            } else {
                ['str', 'dex', 'con', 'int', 'wis', 'cha'].forEach(function(k) {
                    document.getElementById('bonus-' + k).innerText = '';
                });
            }
            checkDragonBlessing();
            checkFaithAndRace();
            calcStats();
        }

        // ============================================================
        //  属性购点
        // ============================================================
        function getCost(v) {
            return v <= 13 ? v - 8 : (v === 14 ? 7 : 9);
        }

        function changeAttr(attr, delta) {
            var next = baseAttrs[attr] + delta;
            if (next < 8 || next > 15) return;
            var diff = getCost(next) - getCost(baseAttrs[attr]);
            if (ccPoints - diff < 0) return;
            baseAttrs[attr] = next;
            ccPoints -= diff;
            document.getElementById('base-' + attr).innerText = next;
            document.getElementById('cc-points').innerText = ccPoints;
            calcStats();
        }

        // ============================================================
        //  技能树（完整版 - 所有职业数据都在这里）
        // ============================================================
        var dbSkills = {
            "无职业": [],
            "战士": [
                { lvl: 1, n: "武器专精（选一·剑/斧/矛/锤/弓）", c: 1, d: "[被动] 该类武器攻击检定+1" },
                { lvl: 1, n: "重甲熟练", c: 1, d: "[被动] 重甲无移动惩罚" },
                { lvl: 1, n: "战吼", c: 1, d: "SP2 | 周围友军下一轮攻击+1" },
                { lvl: 1, n: "横扫", c: 1, d: "SP2 | 力量检定成功，单次近战命中相邻两目标" },
                { lvl: 3, n: "武器专精进阶", c: 2, d: "[被动] 已选武器攻击检定再+1（与Lv1叠加共+2）" },
                { lvl: 3, n: "不屈", c: 2, d: "[被动·触发] HP归零时体质豁免DC15，成功保留1HP，1次/战斗" },
                { lvl: 3, n: "嘲讽", c: 2, d: "SP3 | 迫使一名敌人接下来2轮优先攻击你" },
                { lvl: 3, n: "战斗架势", c: 2, d: "SP2切换 | 战斗开始时免费选一：猛攻（攻+2防-2）/固守（防+2攻-2）/均衡" },
                { lvl: 5, n: "武器大师", c: 3, d: "[被动] 所有武器攻击检定+1" },
                { lvl: 5, n: "二次攻击", c: 3, d: "[被动] 每轮1次额外攻击" },
                { lvl: 5, n: "死战", c: 3, d: "[被动·升级不屈] DC降至10" },
                { lvl: 5, n: "反击", c: 3, d: "SP2 [反应] 被近战攻击后反击一次，1次/轮" },
                { lvl: 7, n: "三次攻击", c: 4, d: "[被动] 每轮2次额外攻击" },
                { lvl: 7, n: "武器专精大师", c: 4, d: "[被动] 已选武器暴击范围19-20" },
                { lvl: 9, n: "四次攻击", c: 5, d: "[被动] 每轮3次额外攻击" },
                { lvl: 9, n: "钢铁意志", c: 5, d: "[被动] 免疫恐惧、魅惑；精神类效果豁免优势" },
                { lvl: 9, n: "压制打击", c: 5, d: "SP4 | 近战命中后目标力量或敏捷豁免DC18，失败则缴械或击倒（选一）" },
                { lvl: 11, n: "武器至尊", c: 6, d: "[被动·升级] 已选武器暴击范围18-20，暴击伤害骰×3" },
                { lvl: 11, n: "势不可挡", c: 6, d: "[被动] 移动不因敌人借机攻击而中断；冲锋期间免疫束缚和倒地" },
                { lvl: 11, n: "破甲", c: 6, d: "SP5 | 下一次攻击无视目标一半防御值" },
                { lvl: 13, n: "战争化身", c: 7, d: "SP8 | 进入战争状态：攻击检定+3，每轮额外攻击再+1，持续5轮，结束后力竭2轮" },
                { lvl: 13, n: "绝对反击", c: 7, d: "[被动·升级] 每轮可反击次数=力量修正，且反击命中追加一次额外攻击" },
                { lvl: 15, n: "传说一击", c: 8, d: "SP10 | 1次/战斗，单次攻击伤害骰全部取最大值+力量修正×3" },
                { lvl: 15, n: "不死战魂", c: 8, d: "[被动·升级] HP归零时自动成功保留1HP，且接下来2轮攻击优势；2次/日" },
                { lvl: 17, n: "万军之敌", c: 9, d: "[被动] 被3名以上敌人包围时全属性修正+2，所有攻击获优势" },
                { lvl: 17, n: "终焉之剑", c: 9, d: "SP12 | 1次/日，宣告一名敌人为终焉目标：对其所有攻击自动暴击，持续至目标死亡或3轮结束" },
                { lvl: 19, n: "剑圣", c: 10, d: "[被动] 所有武器攻击检定+3；暴击范围17-20；暴击伤害骰×4；每轮攻击次数无上限（受SP限制）" }
            ],
            "骑士": [
                { lvl: 1, n: "盾牌专精", c: 1, d: "[被动] 持盾防御额外+1" },
                { lvl: 1, n: "骑士誓言", c: 1, d: "SP2 | 战前宣告誓言（守护某人/击杀某敌），完成后全员恢复1D8+1HP" },
                { lvl: 1, n: "挑衅", c: 1, d: "SP1 | 强制一名敌人下次攻击目标只能是你" },
                { lvl: 1, n: "钢铁壁垒", c: 1, d: "[被动] 本回合未移动时，AC额外+1" },
                { lvl: 3, n: "盾墙", c: 2, d: "SP3 | 本回合自身及相邻友军防御+2" },
                { lvl: 3, n: "骑士光环", c: 2, d: "[被动] 周围友军意志豁免+1" },
                { lvl: 3, n: "圣盾", c: 2, d: "SP4 | 圣光护盾吸收骑士等级×5伤害，持续3回合" },
                { lvl: 3, n: "不屈意志", c: 2, d: "[被动] HP低于30%时，所受伤害-2" },
                { lvl: 5, n: "光环强化", c: 3, d: "[被动·升级] 光环范围翻倍，效果+1" },
                { lvl: 5, n: "守护誓言", c: 3, d: "SP3 [反应] 替一名相邻友军承受一次攻击全部伤害" },
                { lvl: 5, n: "盾牌反击", c: 3, d: "[被动] 成功格挡时反击造成力量修正伤害" },
                { lvl: 7, n: "不死光环", c: 4, d: "[被动] 周围友军HP归零时自动成功一次死亡豁免，每人每日1次" },
                { lvl: 7, n: "审判冲锋", c: 4, d: "SP5 | 冲锋时暴击范围18-20" },
                { lvl: 9, n: "誓言领域", c: 5, d: "[被动] 光环扩大至30尺，友军攻击和豁免各+2" },
                { lvl: 9, n: "铁壁守护", c: 5, d: "SP5 [反应] 本轮内替所有相邻友军承受攻击，伤害减半" },
                { lvl: 9, n: "圣光壁垒", c: 5, d: "SP4 | 自身或友军获得吸收骑士等级×3伤害的护盾，持续3回合" },
                { lvl: 11, n: "圣盾领域", c: 6, d: "SP6 | 护盾扩展为15尺领域，吸收骑士等级×10伤害，友军共享" },
                { lvl: 11, n: "冲锋粉碎", c: 6, d: "[被动·升级] 冲锋命中后目标强制倒地且晕眩1轮（无豁免）" },
                { lvl: 13, n: "王之誓约", c: 7, d: "SP8 | 战斗开始：领域内所有友军获得临时HP=骑士等级×3，持续整场" },
                { lvl: 13, n: "审判执行", c: 7, d: "SP6+MP4 | 对誓言目标冲锋，命中附加4d8光耀伤害+击退30尺" },
                { lvl: 15, n: "永恒光环", c: 8, d: "[被动] 友军攻击+3，豁免+3，防御+2；濒死友军每轮恢复1HP" },
                { lvl: 15, n: "舍身", c: 8, d: "[被动·触发] 友军致死时，骑士瞬间移动承受全部伤害；若骑士因此归零，该友军获得全属性+2（3轮）" },
                { lvl: 17, n: "圣骑士领域", c: 9, d: "SP10+MP8 | 1次/日，50尺圣光领域：友军免疫死亡（HP≥1），敌方攻击劣化，持续5轮" },
                { lvl: 17, n: "终极牺牲", c: 9, d: "SP8（每日1次） | 本回合内，30尺内友军伤害减半，但你承受这些减半后的全部伤害" },
                { lvl: 19, n: "守护神", c: 10, d: "[被动] 50尺内友军HP归零时自动恢复至50%（每人每日1次）；自身归零时爆发圣光：全友军回满HP，自己进入稳定昏迷" }
            ],
            "猎人": [
                { lvl: 1, n: "猎物标记", c: 1, d: "SP2 | 标记一个目标：对其攻击检定+1，追踪时感知优势，同时限1个" },
                { lvl: 1, n: "弓术专精", c: 1, d: "[被动] 弓类武器攻击检定+1" },
                { lvl: 1, n: "陷阱制作", c: 1, d: "SP2 | 制作简单陷阱：触发者1d6伤害，敏捷豁免DC12否则束缚" },
                { lvl: 1, n: "野外生存", c: 1, d: "[被动] 野外觅食与寻路感知优势" },
                { lvl: 3, n: "快速射击", c: 2, d: "SP3 | 连射两箭，分别判定" },
                { lvl: 3, n: "追踪大师", c: 2, d: "[被动·升级] 标记目标痕迹追踪自动成功" },
                { lvl: 3, n: "陷阱强化", c: 2, d: "[被动·升级] 陷阱伤害2d6，DC提升至15" },
                { lvl: 3, n: "弱点洞察", c: 2, d: "SP2 | 对标记目标感知检定DC15，成功得知弱点（对应伤害+1d6）" },
                { lvl: 5, n: "致命狙击", c: 3, d: "[被动·条件] 攻击未察觉你的标记目标时自动暴击" },
                { lvl: 5, n: "三连射", c: 3, d: "SP4 | 快速射击升级为三箭" },
                { lvl: 5, n: "野兽伙伴", c: 3, d: "[被动] 获得忠诚野兽伙伴（狼/鹰/猎犬），辅助战斗和追踪" },
                { lvl: 5, n: "毒药精制", c: 3, d: "SP2 | 用魔兽素材制毒涂于箭矢，效果视素材而定" },
                { lvl: 7, n: "死地标记", c: 4, d: "[被动·升级] 标记目标暴击范围18-20" },
                { lvl: 7, n: "箭雨", c: 4, d: "SP5 | 对一片区域所有目标各进行一次攻击检定" },
                { lvl: 9, n: "五连射", c: 5, d: "SP6 | 快速射击升级为五箭" },
                { lvl: 9, n: "绝对追踪", c: 5, d: "[被动·升级] 标记目标无论距离多远均可感知方向，且标记不消失直到目标死亡" },
                { lvl: 9, n: "陷阱大师", c: 5, d: "[被动·升级] 陷阱伤害4d6，DC20，可同时布置3个" },
                { lvl: 11, n: "重力穿甲箭", c: 6, d: "SP5 | 将弓弦张力拉至极限的破甲直射：下一箭无视目标非传奇级防具的防御加成，强行击穿中甲/重甲的缝隙接缝，但对纯能量体/软泥怪等无甲目标无效" },
                { lvl: 11, n: "野兽伙伴进化", c: 6, d: "[被动·升级] 伙伴成长为三阶高危魔兽级别（基础属性大幅提升），获得独立轮次与特殊追猎能力" },
                { lvl: 11, n: "领地嗅觉", c: 6, d: "[被动] 只要处于非人工铺设地砖的野外环境：先攻检定总获得+5修正，且免疫环境地形伪装的检定伏击" },
                { lvl: 13, n: "心眼·必中之弦", c: 7, d: "SP8 | 1次/战斗。花费完整1个标准动作与1个移动动作深呼吸瞄准：该次射击在此距离内无视天气风阻乱流，攻击检定获得超级优势（投3次d20取最高），命中后伤害骰直接取满值" },
                { lvl: 13, n: "风暴暴雨", c: 7, d: "SP7 | 极度考验肌肉爆发的高速抛射：对R60尺内的区域进行大规模箭矢洗地。区域内所有目标进行敏捷豁免DC(10+敏捷修正)，失败则承受2次武器伤害掷骰，且附加2d6区域穿刺飞溅伤害" },
                { lvl: 15, n: "死穴标记", c: 8, d: "[被动·升级] 原死神标记替换。消耗自由动作在脑内构建目标解剖图：对被标记目标的所有伤害最终结算增加+50%（物理层面的脏器摧毁），但标记期间你的防御值-2（全神贯注导致破绽）" },
                { lvl: 15, n: "极意曲射", c: 8, d: "SP6 | 违背常理的弹道学：射出的箭矢可通过极其刁钻的抛物线或撞击坚硬地形发生跳弹，完全无视目标的【半掩挡/四分之三掩盖】。只要目标并未处于多维全封闭的掩体内，即可发动不减免修正的打击" },
                { lvl: 17, n: "超视距·流星坠", c: 9, d: "SP10 | 1次/日。舍弃弓胎寿命的超载狙杀：射程延展至视觉极限（至多1英里），箭矢受物理急加速产生局部音爆，无视途中微小障碍物。命中目标承受 8d12 + (敏捷修正×4) 点穿刺暴击伤害。对等阶低于自身的猎物极大概率一击毙命" },
                { lvl: 17, n: "猎神之眼", c: 9, d: "[被动] 将环境感知化为本能：攻击锁定状态下暴击范围扩至16-20。已标记过的目标，1个月内在10公里半径内都无法向你完全隐匿体味与地标痕迹" },
                { lvl: 19, n: "崩星绝杀", c: 10, d: "SP15 | 1次/日，以气血和肌肉撕裂为代价射出的一矢。突破音障的物理动能直接粉碎沿途一切非神话级的力场护盾与拦截魔法。目标若敏捷豁免失败（DC22），强制承受 12d8 + 敏捷修正×5 点破坏伤害；即使被传说法术格挡减伤，其动能余波依然对目标造成击飞并进入内脏出血状态" }
            ],
            "斥候": [
                { lvl: 1, n: "潜行", c: 1, d: "[被动] 隐藏时敏捷检定优势" },
                { lvl: 1, n: "巧手", c: 1, d: "[被动] 开锁/解除陷阱/扒窃敏捷优势" },
                { lvl: 1, n: "敏锐听觉", c: 1, d: "[被动] 察觉异常声音感知优势" },
                { lvl: 1, n: "暗杀", c: 1, d: "[被动·条件] 攻击未察觉自身的目标伤害+1d6" },
                { lvl: 3, n: "闪避本能", c: 2, d: "SP2 [反应] 被攻击时敏捷豁免DC=攻击值，成功完全闪避" },
                { lvl: 3, n: "伪装", c: 2, d: "SP2 | 改变外貌和声音，持续智力修正小时，社交优势" },
                { lvl: 3, n: "二段跳", c: 2, d: "SP1 | 借力跳跃到达原本无法触及位置" },
                { lvl: 3, n: "毒刃", c: 2, d: "SP2 | 武器涂毒，命中后目标体质豁免否则中毒" },
                { lvl: 5, n: "暗杀强化", c: 3, d: "[被动·升级] 暗杀伤害提升至3d6" },
                { lvl: 5, n: "无形", c: 3, d: "[被动·条件] 在阴影中静止时视为隐形" },
                { lvl: 5, n: "情报网络", c: 3, d: "SP2 | 任何城镇中魅力检定获取本地情报" },
                { lvl: 5, n: "闪电反射", c: 3, d: "[被动] 先攻检定优势" },
                { lvl: 7, n: "一击脱离", c: 4, d: "[被动] 攻击后立即移动不触发借机" },
                { lvl: 7, n: "要害命中", c: 4, d: "[被动·升级] 暗杀暴击范围17-20" },
                { lvl: 9, n: "残像迷步", c: 5, d: "SP4 | 极其恐怖的爆发移速。创造一个残留视觉的残影持续1轮，本体同时进入隐匿判定，强烈诱导敌人攻击残影" },
                { lvl: 9, n: "暗杀精通", c: 5, d: "[被动·升级] 暗杀背刺伤害提升至5d6" },
                { lvl: 9, n: "千面人", c: 5, d: "[被动·升级] 极端高超的高级易容术、骨骼缩骨与声带控制。非高阶神术或真视魔法（需高低对抗）无法看穿伪装" },
                { lvl: 11, n: "缩地微步", c: 6, d: "SP5 | 短暂爆发生理极限移动2轮：在这期间不触发任何借机攻击，可利用落脚点在各种墙壁/天花板上极速反弹位移，退出高速状态时的首次攻击检定获优势" },
                { lvl: 11, n: "死点破坏", c: 6, d: "[被动·条件] 对措手不及目标的攻击若暴击，精准破坏其生物机能死穴：目标额外承受4d10刺穿真实伤害（对普通人形敌人效果拔群流血致死，对巨大魔兽仅作用于局部部位）" },
                { lvl: 11, n: "绝对隐匿", c: 6, d: "[被动·升级] 战斗中即使被注视，只要存在任何半身遮挡物，即可使用附赠动作强行利用光影进入隐匿状态" },
                { lvl: 13, n: "夜行者之主", c: 7, d: "[被动] 在昏暗或无光的环境中：防御值+3，视觉彻底适应黑暗，自身第一击绝对优势，且移速翻倍不产生风声" },
                { lvl: 13, n: "致命要害", c: 7, d: "[被动·升级] 暗杀伤害提升至8d6，暴击范围恒定15-20" },
                { lvl: 15, n: "葬刃", c: 8, d: "SP8 | 1次/战斗。对未察觉自身的目标发动割喉攻击：若目标等阶不高于自身，且该击伤害>目标剩余HP的50%，强行绞断神经直接致死。对高阶灾兽/传说生物则转为造成额外的10d8巨额撕裂伤" },
                { lvl: 15, n: "暗巷共振", c: 8, d: "SP6 | 在有建筑的区域激活：安静趴伏1分钟，通过倾听地表震动、微小风声与辨识血型气味，掌握R150尺内所有移动生物的大致位置与数量" },
                { lvl: 17, n: "无隙瞬斩", c: 9, d: "SP10 | 消耗全部力量的极致潜行突进：如瞬移般欺近目标视觉死角发动背刺。本击自动视为暴击，无视一切常规感知境界预警。使用后肌肉轻微拉伤（1个残血体能debuff）" },
                { lvl: 17, n: "极意闪避", c: 9, d: "[被动] 极意反射神经。1次/日，完全洞悉并物理回避一次针对自身的非锁定非概念性攻击判定（范围爆破或纯物理打击），将身体扭曲至理论上的唯一活角" },
                { lvl: 19, n: "永夜行者", c: 10, d: "[被动] 物理刺杀的顶点。暗杀总伤害提升至12d6；每次暴击命中直接切断仇恨链接，自动重新进入隐匿状态；所有对你的攻击检定因抓不住实体而永久承受劣势" }
            ],
            "狂战士": [
                { lvl: 1, n: "狂暴", c: 1, d: "SP4 | 进入狂暴：力量修正+2、防御-2、免疫恐惧，持续体质修正轮，结束后力竭1轮" },
                { lvl: 1, n: "野性直觉", c: 1, d: "[被动] 战斗中察觉检定优势" },
                { lvl: 1, n: "无甲防御", c: 1, d: "[被动] 不穿甲时防御=10+敏捷修正+体质修正" },
                { lvl: 1, n: "狂怒攻击", c: 1, d: "[被动·狂暴中] 近战武器伤害+2" },
                { lvl: 3, n: "狂暴强化", c: 2, d: "[被动·升级] 狂暴力量修正变+3，防御惩罚减为-1" },
                { lvl: 3, n: "不竭狂暴", c: 2, d: "[被动·升级] 狂暴结束后无力竭" },
                { lvl: 3, n: "浴血", c: 2, d: "[被动·条件] HP<50%时攻击检定+1，伤害+1" },
                { lvl: 3, n: "震慑咆哮", c: 2, d: "SP3 | 狂暴中使用，周围敌人意志豁免DC15否则下轮攻击劣化" },
                { lvl: 5, n: "死亡狂暴", c: 3, d: "[被动·条件] HP归零时不倒，继续战斗至狂暴结束；结束时HP仍为0则死亡" },
                { lvl: 5, n: "狂怒连击", c: 3, d: "[被动·狂暴中] 每轮1次额外近战攻击" },
                { lvl: 5, n: "血腥嗅觉", c: 3, d: "[被动·条件] 对HP<50%的敌人攻击优势" },
                { lvl: 7, n: "终极狂暴", c: 4, d: "[被动·升级] 力量修正变+4，暴击范围扩大至18-20" },
                { lvl: 7, n: "血肉镇痛", c: 4, d: "[被动·升级] 原狂暴不灭。死亡狂暴期间绝对屏蔽痛觉，获得物理伤害减半的效果。但所有减免前的真实伤害数值会被后台记录，在狂暴解除瞬间全额返还至枯竭的肉体，极易造成瞬间暴毙。" },
                { lvl: 9, n: "血之狂宴", c: 5, d: "[被动·狂暴中] 每当亲手用冷兵器斩裂敌人致死，喷涌的血气刺激肾上腺素，恢复等于自身等级×2的HP（最高不超上限）" },
                { lvl: 9, n: "地裂斩", c: 5, d: "SP6 | 狂暴中使用，重击地面：R20尺内目标承受3d10钝击伤害+倒地，敏捷豁免DC18减半" },
                { lvl: 9, n: "野蛮抗命", c: 5, d: "[被动] 力量相关的环境检定（如推举巨石、挣脱锁链）直接获得+5修正保底" },
                { lvl: 11, n: "永恒狂暴", c: 6, d: "[被动·升级] 狂暴不再受轮数限制，直到脱离战斗或主动解除（结束后强行进入2级力竭）" },
                { lvl: 11, n: "碎骨", c: 6, d: "[被动·狂暴中] 近战致残：每次暴击时，目标需过体质豁免DC20，失败则一处躯干/肢体粉粹性骨折，该部位机能永久丧失直到神术修复" },
                { lvl: 11, n: "浴血强化", c: 6, d: "[被动·升级] HP<50%时攻击+3且伤害+3；HP低于25%时，伤害骰结算是直接取满值" },
                { lvl: 13, n: "灭世狂暴", c: 7, d: "[被动·升级] 狂暴中力量修正+6，防御惩罚归零（肉体密度极限压缩），暴击范围17-20" },
                { lvl: 13, n: "战争之怒", c: 7, d: "SP8 | 狂暴中使用：本轮释放所有潜力，获得一次完整的额外动作与附赠动作，且所有近战检定优势" },
                { lvl: 15, n: "不朽余火", c: 8, d: "[被动·升级] 死亡狂暴期间，即使HP扣至0以下依然可动作；若战斗结束时所欠HP负值未超过自身【最大HP】，则在结算时强行将HP锁在1点并陷入长休级昏迷；若超过，则尸体直接炸裂崩溃" },
                { lvl: 15, n: "毁灭打击", c: 8, d: "SP10 | 1次/战斗。舍弃兵器耐久的全力一击，单次伤害数值 = 武器基础伤害骰 × 力量修正倍数（最少×3），极易导致普通武器当场粉碎" },
                { lvl: 17, n: "原初狂暴", c: 9, d: "SP15 | 1次/日，进入原初返祖状态：力量与体质修正额外+5，免疫大部分非高阶魔法的心智控制；武器掷骰只要并非自然1，统统视同触发暴击；持续3轮，结束后HP必定降至1且陷入瘫痪" },
                { lvl: 17, n: "战场支配", c: 9, d: "[被动·狂暴中] 野兽威压：R30尺内任何弱于自身阶级的敌人必须通过意志豁免DC22，失败者由于极度战栗，不可将包含你在内的区域作为物理反击首选目标" },
                { lvl: 19, n: "肉身战神", c: 10, d: "[被动] 终极阈值：狂暴状态下力量修正+8，暴击范围15-20，暴击伤害×3。你获得全系元素的物理基础抗性（伤害减半）。HP归零时靠死前执念继续挥刃，唯一的制止条件是：单次承受伤害超越你最大HP，肉体被完全解构或粉烂。" }
            ],
            "元素法师": [
                { lvl: 1, n: "火球", c: 1, d: "MP2 | R60尺，1d8火焰，溅射5尺（敏捷豁免减半）" },
                { lvl: 1, n: "火焰护盾", c: 1, d: "MP2 | 自身，近战攻击者受1d4火伤，持续3轮" },
                { lvl: 1, n: "燃烬之风", c: 1, d: "MP1 | 附赠动作，下一次火系术式附加1d4灼烧伤害" },
                { lvl: 1, n: "水箭", c: 1, d: "MP2 | R30尺，1d8水，击退5尺" },
                { lvl: 1, n: "冰雾护盾", c: 1, d: "MP2 | 自身，远程攻击承受-1罚值，近战攻击者敏捷豁免DC12否则滑倒" },
                { lvl: 1, n: "涟漪步", c: 1, d: "MP1 | 附赠动作，移动+10尺且不受困难地形影响，持续1轮" },
                { lvl: 1, n: "风刃", c: 1, d: "MP2 | R90尺，1d6风，无视部分掩体" },
                { lvl: 1, n: "气旋护盾", c: 1, d: "MP2 | 自身，远程投射物命中-1，范围攻击伤害减半" },
                { lvl: 1, n: "轻身术", c: 1, d: "MP1 | 附赠动作，自身或一友方跳跃距离加倍，坠落伤害减半，持续1分钟" },
                { lvl: 1, n: "岩弹", c: 1, d: "MP2 | R60尺，1d8土，命中后目标移速减半1轮" },
                { lvl: 1, n: "大地护盾", c: 1, d: "MP2 | 自身，物理防御+2，可吸收10点伤害后破碎" },
                { lvl: 1, n: "磐石之握", c: 1, d: "MP1 | R30尺，地表伸出一只石手抓住目标，力量豁免DC13否则无法移动1轮" },
                { lvl: 1, n: "电击", c: 1, d: "MP2 | R60尺，1d10雷，目标若穿金属甲则豁免劣化" },
                { lvl: 1, n: "静电干扰", c: 1, d: "MP2 | 自身周围10尺，敌方远程攻击命中-1，持续3轮" },
                { lvl: 1, n: "雷光步", c: 1, d: "MP1 | 附赠动作，化为闪电移动到30尺内可见位置，路径上生物受到1d4雷伤" },
                { lvl: 1, n: "霜冻射线", c: 1, d: "MP2 | R60尺，1d8冰，目标移动减半1轮" },
                { lvl: 1, n: "寒冰护甲", c: 1, d: "MP2 | 自身，获得临时HP 5点，近战攻击者被减速1轮" },
                { lvl: 1, n: "冻结之触", c: 1, d: "MP1 | 近战，触碰目标体质豁免DC13否则被冻结1轮（无法行动）" },
                { lvl: 1, n: "魔力感知", c: 1, d: "MP1 | 智力检定DC10探测附近魔力源" },
                { lvl: 1, n: "法杖熟练", c: 1, d: "[被动] 使用法杖施法检定+1" },
                { lvl: 3, n: "烈焰爆", c: 2, d: "MP5 | 自身为中心R15尺，3d6火焰，敏捷豁免DC15减半" },
                { lvl: 3, n: "炽热射线", c: 2, d: "MP3 | R120尺，单体，2d8火焰，重击范围+1" },
                { lvl: 3, n: "冰锥术", c: 2, d: "MP5 | 锥形范围，3d6冰，体质豁免DC15失败则冻结1轮" },
                { lvl: 3, n: "水牢术", c: 2, d: "MP4 | R30尺，单体目标被困水球中，每轮体质豁免DC14否则窒息（最多3轮）" },
                { lvl: 3, n: "雷击", c: 2, d: "MP5 | R60尺，3d8雷，目标若穿金属甲则豁免劣化" },
                { lvl: 3, n: "风行者步", c: 2, d: "MP4 | 自身移动速度翻倍且不受机会攻击，持续1轮" },
                { lvl: 3, n: "地震术", c: 2, d: "MP5 | R20尺地面，2d8土，敏捷豁免DC15否则倒地" },
                { lvl: 3, n: "岩壁术", c: 2, d: "MP4 | 在相邻位置升起10×10尺岩壁（HP=法师等级×10），可阻挡移动和视线" },
                { lvl: 3, n: "连锁闪电", c: 2, d: "MP5 | 主目标3d8雷，跳跃至2个次要目标造成一半伤害" },
                { lvl: 3, n: "电磁脉冲", c: 2, d: "MP4 | R20尺爆发，所有构装体眩晕1轮，金属武器暂时磁性失效（攻击劣势）" },
                { lvl: 3, n: "冰棺术", c: 2, d: "MP5 | R30尺，单体目标被坚冰包裹1轮，无法行动但免疫外界伤害" },
                { lvl: 3, n: "凛风冲击", c: 2, d: "MP4 | 锥形范围，3d6冰+敏捷豁免DC15否则击退10尺" },
                { lvl: 3, n: "第二元素", c: 2, d: "[被动] 可选修第二种元素的初级术式（获得对应元素基础），解锁其技能树" },
                { lvl: 3, n: "元素穿透", c: 2, d: "[被动] 穿透目标魔法抗性时自身智力检定获得优势" },
                { lvl: 3, n: "远距施法", c: 2, d: "[附赠动作] 消耗MP额外+1，使单次术式射程+50%" },
                { lvl: 5, n: "炎柱", c: 3, d: "MP8 | 指定一点R10尺火焰柱，5d6火焰，持续3轮（进入或开始回合时受伤）" },
                { lvl: 5, n: "焦土光环", c: 3, d: "MP6 | 自身光环R10尺，持续1分钟，每轮自动对范围内所有敌人造成1d6火焰伤害" },
                { lvl: 5, n: "深渊漩涡", c: 3, d: "MP8 | R15尺区域，4d6水，力量豁免DC15失败被拖入中心并束缚1轮" },
                { lvl: 5, n: "潮汐装甲", c: 3, d: "MP6 | 自身，获得临时HP=智力修正×5，近战攻击者被水幕反击1d4水伤，持续1分钟" },
                { lvl: 5, n: "龙卷风", c: 3, d: "MP8 | R20尺圆柱，高40尺，4d6风，力量豁免DC15失败被卷起并抛出20尺" },
                { lvl: 5, n: "大气装甲", c: 3, d: "MP6 | 自身，获得对远程攻击的伤害减免3点，且移动时无视困难地形，持续10分钟" },
                { lvl: 5, n: "地刺陷阱", c: 3, d: "MP8 | R20尺区域变为针刺地形，进入或开始回合受到2d8穿刺伤害，持续1分钟" },
                { lvl: 5, n: "晶化皮肤", c: 3, d: "MP6 | 自身，物理伤害减免5，但移动速度-10尺，持续10分钟" },
                { lvl: 5, n: "雷暴云", c: 3, d: "MP8 | R20尺高空悬停云团，每轮向随机敌人降下3d6雷击，持续3轮" },
                { lvl: 5, n: "超载", c: 3, d: "MP6 | 自身，接下来三回合雷系术式伤害最大化，但每次施法后自身受到1d4过载伤害" },
                { lvl: 5, n: "冰川裂隙", c: 3, d: "MP8 | 直线50尺，5d6冰，地面变为困难地形持续1分钟，通过需敏捷豁免" },
                { lvl: 5, n: "永恒冻土", c: 3, d: "MP6 | R20尺区域，所有敌人移动速度减半，每轮开始受1d6冰伤，持续1分钟" },
                { lvl: 5, n: "法术反制", c: 3, d: "MP4 | [反应] 反制可见敌方术式，双方智力检定对抗" },
                { lvl: 5, n: "元素亲和", c: 3, d: "[被动] 主元素术式MP消耗-1，最低为1" },
                { lvl: 5, n: "群体施法", c: 3, d: "施法时MP消耗额外+3 | 单体术式扩展至多目标（最高目标数=智力修正值）" },
                { lvl: 7, n: "元素融合·熔岩", c: 4, d: "MP12 | R20尺，5d6火焰+3d6钝击，地面化为熔岩区域持续3轮" },
                { lvl: 7, n: "元素融合·暴风雨", c: 4, d: "MP12 | R30尺，4d6冰+4d6雷，每轮随机击退敌人" },
                { lvl: 7, n: "元素融合·沙尘暴", c: 4, d: "MP12 | R25尺，4d6风+3d6土，所有远程攻击自动失准，移动速度减半" },
                { lvl: 7, n: "元素融合·磁暴", c: 4, d: "MP12 | R20尺，5d8雷，金属目标额外束缚1轮" },
                { lvl: 7, n: "元素融合·冰风暴", c: 4, d: "MP12 | R25尺，4d6冰+3d6风，区域内每轮开始受到1d6冰伤且速度减半" },
                { lvl: 7, n: "元素融合·极寒深渊", c: 4, d: "MP12 | R20尺，5d8冰，失败者冻结2轮，成功速度减半" },
                { lvl: 7, n: "瞬发法术", c: 4, d: "[被动] 1次/短休，一个需要标准动作的术式转为附赠动作释放" },
                { lvl: 7, n: "元素化身", c: 4, d: "MP15 | 1次/长休，躯体半元素化，持续3轮（火：近战反伤2d6，火系+1d6；冰：10尺减速，冰系免前置；风：飞行60尺免借机；土：AC+4，范围+50%）" },
                { lvl: 9, n: "火焰风暴", c: 5, d: "MP12 | R30尺区域，6d6火焰持续3轮，每轮可重选目标" },
                { lvl: 9, n: "大漩涡", c: 5, d: "MP12 | R25尺，5d8水，力量豁免DC16否则被拉向中心无法移动，持续3轮" },
                { lvl: 9, n: "飓风之眼", c: 5, d: "MP12 | R30尺，6d8风+雷，每轮可重新指定方向，区域内远程攻击失准" },
                { lvl: 9, n: "大地吞噬", c: 5, d: "MP12 | R25尺，4d10土+束缚，力量豁免DC18逃脱，持续3轮" },
                { lvl: 9, n: "雷霆万钧", c: 5, d: "MP12 | R40尺锥形，6d8雷，命中金属装备目标则临时削减其AC 2点" },
                { lvl: 9, n: "绝对零度", c: 5, d: "MP12 | R20尺区域，5d8冰冻，失败者陷入深寒僵死（移动清零，不可闪避）持续2轮" },
                { lvl: 9, n: "第三元素", c: 5, d: "[被动] 可选修第三种元素的初级术式。所有已掌握Lv1术式MP消耗恒定减1（最低为1）" },
                { lvl: 9, n: "元素抗拒", c: 5, d: "[被动] 获得主元素属性抗性（伤害减半）；副元素造成的影响豁免检定优势" },
                { lvl: 11, n: "陨石术", c: 6, d: "MP16 | R20尺强力轰击，8d6火焰+4d6钝击，落点结构严重损毁" },
                { lvl: 11, n: "海啸术", c: 6, d: "MP16 | 宽30尺长60尺巨浪，6d6水伤害并击倒，力量豁免DC18" },
                { lvl: 11, n: "风暴召唤", c: 6, d: "MP16 | R50尺高空压制持续5轮，每轮随机对2个敌方投下4d8雷风混合伤害" },
                { lvl: 11, n: "地壳变动", c: 6, d: "MP16 | R30尺地形强制重塑（可生成阻断级岩壁或深渊陷阱）" },
                { lvl: 11, n: "天罚", c: 6, d: "MP16 | 单体目标，10d8雷伤，智力豁免DC20减半，若目标为金属构装体直接摧毁" },
                { lvl: 11, n: "冰河期", c: 6, d: "MP16 | R40尺极端冻结结界持续5轮，每轮造成2d8冰伤，除施法者外移速减半" },
                { lvl: 11, n: "交响施法", c: 6, d: "[动作] 消耗对应的总MP叠加值，同回合内同时结印施展两个不同元素的术式，1次/长休" },
                { lvl: 13, n: "火元素领域", c: 7, d: "MP20 | R40尺，持续5轮。领域内火系伤害+智力修正，敌方火系术式伤害减半" },
                { lvl: 13, n: "水元素领域", c: 7, d: "MP20 | R40尺，持续5轮。领域内水/冰伤害+智力修正，盟友获得水中呼吸和游泳速度" },
                { lvl: 13, n: "风元素领域", c: 7, d: "MP20 | R50尺，持续5轮。领域内友方飞行速度+30尺，风系暴击率+1" },
                { lvl: 13, n: "土元素领域", c: 7, d: "MP20 | R40尺，持续5轮。领域内友方AC+2，每次受到近战攻击可反弹1d6土伤" },
                { lvl: 13, n: "雷元素领域", c: 7, d: "MP20 | R40尺，持续5轮。领域内雷系术式可额外弹跳一次，友方获得电击抗性" },
                { lvl: 13, n: "冰元素领域", c: 7, d: "MP20 | R40尺，持续5轮。领域内每轮自动对敌方造成1d6冰伤，友方冰系伤害+智力修正" },
                { lvl: 13, n: "同构转化", c: 7, d: "[被动] 可将已知法术结构转化为任何已掌握的元素属性（例：水球代替火球），保留原判定范围仅更变伤害类型" },
                { lvl: 15, n: "万火归宗", c: 8, d: "[被动] 所有火系术式MP消耗-2（最低1），范围技可自由选择目标不伤队友" },
                { lvl: 15, n: "万流归元", c: 8, d: "[被动] 所有水系术式射程+50%，水牢术可同时囚禁两个目标" },
                { lvl: 15, n: "万象风语", c: 8, d: "[被动] 风系术式射程变为1.5倍，风刃可攻击两个相邻目标" },
                { lvl: 15, n: "不动如山", c: 8, d: "[被动] 土系术式施放时自身免疫强制移动和倒地，岩壁HP翻倍" },
                { lvl: 15, n: "迅雷不及", c: 8, d: "[被动] 所有雷系术式的先攻权获得优势，电击射程提升至120尺" },
                { lvl: 15, n: "绝对零度·被动", c: 8, d: "[被动] 霜冻射线有概率冻结目标（若造成伤害超过目标体质豁免DC，则冻结1轮）" },
                { lvl: 15, n: "毁灭重压", c: 8, d: "MP25 | 1次/长休。R50尺区域10d10混合元素直接坍塌。目标体质或敏捷豁免DC20，失败承受全额伤害，成功则减半" },
                { lvl: 17, n: "元素篡夺", c: 9, d: "[被动] 代替魔力构建，施法者可通过消耗等量SP（体力）来强制驱使环境中已存在的对应元素，作用范围R100尺" },
                { lvl: 17, n: "伪法则剥夺", c: 9, d: "MP30 | 1次/长休。选定一种元素在R100尺内实行绝对剥夺。5轮内除施法者本身外，任何个体的该元素法术强制失效" },
                { lvl: 17, n: "不灭之炎", c: 9, d: "MP25 | 1次/长休。选定自身或一友方，死后可立即以半血复活，并释放一次免费烈焰爆" },
                { lvl: 17, n: "深海沉睡", c: 9, d: "MP25 | 1次/长休。R50尺区域内敌方全体昏睡2轮（不死生物/构装体免疫），无需专注" },
                { lvl: 17, n: "真空绝息", c: 9, d: "MP25 | 1次/长休。R30尺区域内空气被抽干，生物每轮体质豁免DC18否则窒息1轮，持续3轮" },
                { lvl: 17, n: "石化凝视", c: 9, d: "MP25 | 1次/长休。单体目标体质豁免DC20，失败则永久石化（解石化需高等复原术）" },
                { lvl: 17, n: "雷神附体", c: 9, d: "MP25 | 1次/长休。化身雷电，3轮内免疫雷伤，每次移动可附带4d6雷伤于路径敌人" },
                { lvl: 17, n: "永冻冰柩", c: 9, d: "MP25 | 1次/长休。单体目标永久冻结（除非被高等解魔法解除），期间目标不会死亡但无法行动" },
                { lvl: 19, n: "贤者源态法则", c: 10, d: "[被动] 获得元素化身体质。1次/长休可开启源态，期间施展所有元素术式不消耗MP，持续3轮。结束时必须进行体质豁免DC22，若失败，回路将遭遇重度晶化反噬（最大HP永久-5或直到接受传说级净化修复）" },
                { lvl: 19, n: "焚天法则", c: 10, d: "开启源态时，火系术式伤害骰取最大值；结束时体质豁免DC+5，反噬风险加剧" },
                { lvl: 19, n: "永恒冰河", c: 10, d: "开启源态时，所有水/冰术式附加减速效果（移动减半），且冻结状态延长1轮" },
                { lvl: 19, n: "天空主宰", c: 10, d: "开启源态时，获得完美飞行（悬浮），且所有风系伤害附加1d8音爆伤害" },
                { lvl: 19, n: "大地意志", c: 10, d: "开启源态时，自身周围20尺内地面化为流沙（敌人移动减半），且每轮自动对一名敌人发动免费磐石之握" },
                { lvl: 19, n: "永劫雷狱", c: 10, d: "开启源态时，全场所有敌人每轮受到1d12雷伤，且自身雷系术式无需专注即可维持" },
                { lvl: 19, n: "霜寒神域", c: 10, d: "开启源态时，全场温度骤降，所有敌方获得极度严寒（每轮体质豁免DC20否则受到2d8冰伤并减速）" }
            ],
            "符文师": [
                { lvl: 1, n: "符文刻印", c: 1, d: "MP2+矿石粉末（等级×1银盾） | [动作] 将单效果术式刻录于武器/防具，激活后释放" },
                { lvl: 1, n: "附魔基础", c: 1, d: "MP3+矿石粉末 | [动作] 装备附加+1属性（攻击/防御/对应元素抗性选一），持续至下一次长休前" },
                { lvl: 1, n: "储存符文", c: 1, d: "MP2+符文石 | [动作] 储存一道已知术式于空符文石，任何持有者可用动作捏碎激活" },
                { lvl: 1, n: "符文解析", c: 1, d: "[被动] 阅读和解析符文结构法阵时，智力(奥术)检定获得优势" },
                { lvl: 3, n: "多重刻印", c: 2, d: "[被动] 允许单件防具或武器满载两个相容的符文效果" },
                { lvl: 3, n: "触发符文", c: 2, d: "MP3 | [动作] 为已刻录符文设定物理触发条件（重力接触/解密错误/近距生物热源检测），有效期24小时" },
                { lvl: 3, n: "结界术", c: 2, d: "MP4~6 | [动作] 布置固定范围符文阵列——警戒结界(MP4/R30尺，潜行对抗施法者智力)、防御结界(MP5/R15尺，阵内友防+1)、伤害结界(MP6/R10尺，敏捷DC14否则2d6元素)" },
                { lvl: 3, n: "符文堆叠", c: 2, d: "[被动] 最多允许三个同名普通符文叠加，效果呈1.5倍而非线性倍增" },
                { lvl: 5, n: "附魔进阶", c: 3, d: "[被动·升级] 一件装备可同时兼具两种增益（防/攻）或单一属性+2" },
                { lvl: 5, n: "微型化刻印", c: 3, d: "[被动] 普通体积装备符文刻印上限提升至四个" },
                { lvl: 5, n: "传送阵（基础）", c: 3, d: "MP10+5金盾级魔力矿石 | [仪式仪轨：10分钟] 两地间建立单向临时转移通道，距离受智力修正影响（极值100公里内）" },
                { lvl: 5, n: "符文护壁", c: 3, d: "MP6 | [反应] 遭受攻击前展开发光阵列，获得临时充能白甲：吸收伤害量=智力修正×5。破裂时过量伤害由本体承担" },
                { lvl: 7, n: "虚空刻印", c: 4, d: "施法MP强制翻倍 | [被动] 允许徒手在纯粹的空气甚至水体中强行构筑短暂符文阵列，剥离对物质载体的依赖" },
                { lvl: 7, n: "传送网络", c: 4, d: "MP15+大量珍稀矿石 | [建筑级技艺] 构建多个永久双向枢纽（需在另一端有已知锚点接入）。每次使用仍需常规充能" },
                { lvl: 7, n: "符文巨构（雏形）", c: 4, d: "特殊 | [非战斗长期驻点项目] 允许将整个堡垒或防御攻势转化为符文承载体" },
                { lvl: 9, n: "附魔大师", c: 5, d: "[被动·升级] 极限附魔增强至+3，且可规避相互排斥法则（如水火并存）" },
                { lvl: 9, n: "空间封锚", c: 5, d: "MP8 | [动作] 空间区域化控制。在R30尺内刻录位移陷阱：区域内瞬发型折跃/传送强行失效，入侵者智力检定劣化" },
                { lvl: 9, n: "符文铠甲", c: 5, d: "MP8 | [附赠动作] 激活衣服布料内的预埋暗纹。防御临时+4，获得双项元素抗性+2。持续3轮" },
                { lvl: 11, n: "永久附魔（伪）", c: 6, d: "特殊 | 耗费高阶魔兽精血与秘银，附魔效果可维系至装备本体磨损判定归零，不再由于长休清空" },
                { lvl: 11, n: "禁制结界", c: 6, d: "MP12 | R20尺物理绝对结界。内部除施放者授权单位外，一切魔力网路被阻断，持续轮数=智力修正值" },
                { lvl: 11, n: "构装傀儡连结", c: 6, d: "MP10+中型核心素材 | [召唤类] 激发一个无生命金属造物。HP=施法者等级×8。免疫精神控制，执行底度复杂度战斗指令" },
                { lvl: 13, n: "万象刻录", c: 7, d: "[被动] 目击某项显性法术后（不超过超凡阶），可花费该术式原始双倍MP强度试将其解析为符文矩阵封装备用。必须即时判定智力DC18" },
                { lvl: 13, n: "要塞级枢纽", c: 7, d: "MP15 | [建筑级阵列] 覆盖范围R100尺。内部署复合嵌套结界（警戒+防御+伤害），无外部魔力注入可自循环24小时。强行摧毁需攻破施法者设立的三重锚点" },
                { lvl: 15, n: "史诗级模具", c: 8, d: "特殊 | 具备接手神话阶素材/远古骨骸进行安全魔力重塑的技术通道（极大降低加工期间的爆炸殉爆概率）" },
                { lvl: 15, n: "即死敕令", c: 8, d: "MP18 | [动作] 接触型高阶单体恶咒符。触发时目标强制体质豁免DC20：失败则受到10d10真伤濒死；成功仍承受前置8d8力场侵蚀。" },
                { lvl: 17, n: "法则拓印", c: 9, d: "MP25+自身当前HP折损20% | [受限动作] 将铭文嵌入法则断层。例如：指定一扇‘神话阶锁死门’获得概念通过权。无法用于绝对免疫伤害，但可强制改变一次针对自身的死局攻击判定偏转（1次/长休）" },
                { lvl: 17, n: "不灭城塞", c: 9, d: "特殊 | 提供足以使一座中区城邦在魔王威压下维持十日不崩的永久广域城防阵列编纂蓝本" },
                { lvl: 19, n: "矩阵同化源", c: 10, d: "[被动] 化身阵列终端。免除一切不超过超凡阶术式的物质载体依赖；所有常驻符文布制MP消耗判定为1点；当前可同时独立运作并维持激活的矩阵结界数量不再受限，但总体荷载受限于施法者智力修正值阈值（超载则施法者大脑物理宕机、陷入深度昏迷）" }
            ],
            "塑能师": [
                { lvl: 1, n: "魔力弹", c: 1, d: "MP2 | [动作] R120尺，1d10力场伤害。此伤害属纯能量态，无视常规元素抗性" },
                { lvl: 1, n: "魔力盾", c: 1, d: "MP2 | [附赠动作] 展开微型力场，防御值临时+2，持续至主动解除或施法者昏迷" },
                { lvl: 1, n: "魔力感知强化", c: 1, d: "[被动] 魔力源探测自动检定，可精确分辨半径60尺内的魔力强度量级和学派归属" },
                { lvl: 1, n: "集中塑能", c: 1, d: "[被动] 施法过程中遭受物理打断时，智力检定获得+2修正（基础DC=10+所受伤害/2）" },
                { lvl: 3, n: "魔力刃", c: 2, d: "MP4 | [动作] 凝聚高密度魔力为近战武器形态。命中视同近战魔法检定，2d6力场伤害，视为魔法武器，持续时间=智力修正×3轮" },
                { lvl: 3, n: "魔力茧", c: 2, d: "MP5 | [动作] R10尺内包裹自身或一友军。1轮内绝对吸收不超过超凡阶的常规伤害。茧内目标处于物理静止状态，无法移动或攻击" },
                { lvl: 3, n: "魔力爆破", c: 2, d: "MP5 | [动作] 接触点释放极化魔力。主目标3d8力场伤害，R10尺内其他单位敏捷豁免DC14，失败受2d6溅射伤害" },
                { lvl: 3, n: "能量分身", c: 2, d: "MP4 | [动作] 剥离部分魔力形成无智力半透明诱饵。HP=等级×5，可代受单体锁定类攻击，本身无法动作" },
                { lvl: 5, n: "多重构装", c: 3, d: "[被动] 拓宽回路带宽，允许同时维持并控制最多两个独立的魔力构装体/分身" },
                { lvl: 5, n: "力场穿透", c: 3, d: "[被动] 魔力弹与魔力刃攻击时，无视非附魔材质掩体提供的一半掩护加成" },
                { lvl: 5, n: "魔力潮汐", c: 3, d: "MP8 | [反应] R30尺。敌方施法时触发智力对抗检定：若胜出，削弱该术式1级伤害骰，并将其消散的残波转化为自身下回合临时可用MP（数值=敌方术式等级×2）" },
                { lvl: 7, n: "速发塑能", c: 4, d: "[被动] 1次/短休。允许将一个消耗动作的塑能系术式降级为附赠动作释放。本轮不可再释放同等级术式" },
                { lvl: 7, n: "湮灭", c: 4, d: "MP15 | [动作] 极高密度单体打击。8d10力场伤害，无视护盾值加成。代价：因力场反坐力，施法者自身立即承受3d6（不可豁免）力场反噬" },
                { lvl: 9, n: "魔力巨构", c: 5, d: "MP10 | [动作] 凝聚大型构装体（无面巨人）：HP=等级×10，拥有独立战斗轮次，近战攻击3d8力场伤害，移动速度20尺，持续5轮" },
                { lvl: 9, n: "重压护盾", c: 5, d: "MP8 | [动作] 魔力盾高阶变体：生成吸收力场（护盾容量=智力修正×15）。力场被击碎瞬间，对半径10尺内所有单位（含友军）造成等同于破盾溢出值的震荡伤害" },
                { lvl: 9, n: "过载弹", c: 5, d: "MP8 | [动作] 3d10单体力场打击。命中后目标需体质豁免DC16，失败则引发二次爆缩，对R10尺造成2d10溅射" },
                { lvl: 11, n: "魔力洪流", c: 6, d: "MP12 | [动作] 连续释放5发小型魔力弹，可分配至R120尺内不同目标。每发需独立进行远程法术攻击检定，单发伤害2d10" },
                { lvl: 11, n: "意志之壁", c: 6, d: "[被动] 若未穿戴重甲，计算防御值时允许使用智力修正完全替代敏捷修正加值" },
                { lvl: 11, n: "力场偏转", c: 6, d: "[反应] 遭受纯魔法远程攻击时，智力检定DC=（术式消耗MP×2）。成功则以力场强制滑开术式轨迹，使其偏离无效化，并恢复等量MP" },
                { lvl: 13, n: "星辰坠击", c: 7, d: "MP18 | [动作] 单体6d12高维力场打击。目标必须进行力量豁免DC18：失败则被砸倒在地，当前维持的所有非永久性魔法增益强制消散" },
                { lvl: 13, n: "高压领域", c: 7, d: "MP15 | [动作] R30尺重力扭曲场，持续5轮。区域内除施法者外，所有单位移动速度减半，且任何带有物理弹道的远程攻击检定强制劣化" },
                { lvl: 15, n: "万象崩塌", c: 8, d: "MP22 | [动作] R40尺宏观破坏。8d10力场伤害。目标敏捷豁免DC20：失败承受全额破坏且部分附魔防具短路1轮；成功伤害减半。对神话阶目标的控制判定无效。" },
                { lvl: 15, n: "同源分身", c: 8, d: "MP12+当前HP切除1/4 | [动作] 创造完美复刻分身。共享全属性与感官，可独立执行移动与施法判定（每轮限1次Lv5以下术式）。阵亡时本体承受精神震荡" },
                { lvl: 17, n: "纯能塑体", c: 9, d: "[被动] 所有塑能基础术式伤害骰硬性升阶（d6→d8→d10→d12）。基础术式（Lv5以下）MP消耗减少25%（向下取整）" },
                { lvl: 17, n: "次元断层", c: 9, d: "MP25 | [动作] 1次/长休。指定R100尺内一点，撕裂R10尺空间。普通/超凡/精英阶目标体质豁免DC22失败直接绞杀即死；史诗及以上目标强制承受10d12空间割裂伤害。施展后该区域空间结构受损，三日内任何传送术式经过该地将引发不可控爆炸。" },
                { lvl: 19, n: "塑能力场阈值", c: 10, d: "[动作] 1次/月（自然恢复）。激活【暴走】态：关闭肉身回路保护栓，接下来（智力修正）局轮数内，思维可直接凝结出已掌握塑能术式，无需动作、无视当前MP余额强制释放（魔力弹基础伤害更变为5d12力场）。代价：状态结束时，每透支的1点MP将转化为物理层面的1点细胞撕裂真实伤害；若以此法耗尽HP归零，身躯将化为纯净魔力粉尘，物理学层面抹杀，无法通过常规复活手段挽救。" }
            ],
            "死灵法师": [
                { lvl: 1, n: "尸术·唤醒", c: 1, d: "MP3 | [动作] 操控一具完整凡阶尸骸，持续持续时间视同智力修正(小时)。攻击力1d4+智力修正。同一时间仅能维持1具" },
                { lvl: 1, n: "灵术·感知亡灵", c: 1, d: "MP1 | [附赠动作] 自动探知R50尺内一切亡灵、非自然尸骸及暗属性残留魔力的存在" },
                { lvl: 1, n: "生命吸取", c: 1, d: "MP2 | [动作] 近战魔法攻击命中。吸取目标1d6生命值恢复自身等量HP。对机械与不死生物无效" },
                { lvl: 1, n: "诅咒·虚弱", c: 1, d: "MP3 | [动作] 目标体质豁免DC15。失败则力量修正额外-1（物理伤害降低），持续3轮" },
                { lvl: 3, n: "尸术·死兵队", c: 2, d: "MP6 | [动作] 唤醒数量扩充。可同时操控至多（智力修正）具低阶尸骸。超出该数值将导致精神反噬" },
                { lvl: 3, n: "灵术·亡灵沟通", c: 2, d: "MP2 | [仪式·10分钟] 与游荡亡灵或新鲜尸骸对话。对方只保留生前片段记忆，且智力低下，无法回答复杂逻辑问题" },
                { lvl: 3, n: "诅咒·疫病", c: 2, d: "MP4 | [动作] 目标体质豁免DC15。失败则感染死灵疫病，每轮开始时承受1d4暗属性/毒素混合伤害，且无法自然恢复HP。持续至豁免成功或受到净化" },
                { lvl: 3, n: "骨墙", c: 2, d: "MP5 | [动作] 从地面升起长30尺、高10尺、厚1尺的骨质墙壁。HP=等级×8，作为全掩体" },
                { lvl: 5, n: "尸术·高阶不死兵", c: 3, d: "MP8 | [动作] 需提供精英阶以上保存完好的尸体。制造保留生前部分战技的行尸，攻击力1d8+力/敏修正。占用3个普通死兵的精神控制槽位" },
                { lvl: 5, n: "灵魂抽取", c: 3, d: "MP6 | [反应] 针对R30尺内刚刚陷入濒死（HP为0）的活体目标。目标若死亡，法师恢复2d8HP且临时智力修正+1，持续至短休" },
                { lvl: 5, n: "诅咒·命锁", c: 3, d: "MP7 | [动作] 目标体质或感知（取高）豁免DC16。失败则其攻击检定与所有豁免检定陷入受诅劣化状态，持续至法师失去意识或被高阶神官净化" },
                { lvl: 7, n: "不死军团", c: 4, d: "[被动·升级] 基础死兵队控制上限提升至（智力修正×3）。允许指定一具高阶不死兵执行粗级的自动索敌与集结指令" },
                { lvl: 7, n: "灵魂剥离", c: 4, d: "MP12 | [动作] 对HP低于最大值50%的活体施放。目标体质豁免DC18：失败则灵魂被强行剥离暂存，躯体陷入失魂植物人状态（持续智力修正×轮）；成功仍承受5d6精神真实伤害" },
                { lvl: 9, n: "尸术·死亡骑士", c: 5, d: "MP10 | [仪式·1小时] 需史诗阶或高阶骑士身骨。制造武装不死战将：HP=死法等级×5，攻击力2d8+智力修正。具备独立战术判断，免疫恐惧与魅惑。占用5个死兵槽位" },
                { lvl: 9, n: "灵术·灵魂束缚", c: 5, d: "MP8 | [动作] 将游荡亡魂转化为永久灵体仆从（无物理干涉力），可超视距共享视觉与听觉。至多维持数量=感知修正" },
                { lvl: 9, n: "诅咒·衰亡", c: 5, d: "MP8 | [动作] 目标体质豁免DC18。失败者最大HP上限每轮衰减1d8，直至其挣脱或衰减至1（不致死，但极度虚弱）。衰减的上限需长休方能恢复" },
                { lvl: 11, n: "亡灵领主", c: 6, d: "[被动·升级] 掌控力突破。控制上限再次扩增至（智力修正×5）具基础死兵，或允许同时独立编排最多3具死亡骑士" },
                { lvl: 11, n: "灵魂牢笼", c: 6, d: "MP10 | [动作] 封印一个刚游离的完整敌方灵魂放入魂匣。可作为消耗品捏碎：爆发3d8暗属性区域伤害，或为法师自身强行灌注（恢复法师等级×3的HP）" },
                { lvl: 11, n: "负能量场", c: 6, d: "MP8 | [动作] R20尺持续领域环境改造。持续1分钟。区域内活体生物每轮开始受1d6暗属性环境伤害；死灵法师及其麾下不死生物每轮自动恢复1d6 HP" },
                { lvl: 13, n: "不死化（赐福）", c: 7, d: "MP15+价值100金盾防腐材料 | [仪式·8小时] 将一自愿活体目标改造成高阶不死亚种。保留理智，免疫毒素/疾病/精神控制/窒息。代价：该目标无法再被常规圣光与药剂治愈，且遭受火/光属性伤害翻倍" },
                { lvl: 13, n: "诅咒·死印", c: 7, d: "MP12 | [动作] 单体必杀印记。施加后接下来的3轮中，目标每轮必须进行体质豁免DC20。若累计出现3次失败，且目标不具有神话阶或传说命格，则直接心跳停止（即死）。期间若累计3次成功则印记爆裂剥落" },
                { lvl: 15, n: "灵魂军团", c: 8, d: "MP18 | [动作] 唤醒底土的沉尸。R30尺区域变为骨沼：区域内敌方移动速度强制减半，且每轮开始受到4d6暗属抓挠伤害" },
                { lvl: 15, n: "死亡领域", c: 8, d: "[被动] 将R20尺确立为同化光环。区域内死亡的任何（非神话阶/非传说）生物，在下回合自动转化为普通死兵为你作战。代价：每自动转化一具，法师当前最大HP临时扣除1点（脱离战斗后尸体崩解且HP上限恢复）" },
                { lvl: 17, n: "灵魂操纵", c: 9, d: "MP20 | [动作] 对活体智力豁免DC22。失败则法师精神直接覆盖对方回路，夺取目标身体的绝对控制权1d4轮（期间死灵法师的本体处于无防御僵立状态）" },
                { lvl: 17, n: "不朽的巫妖之躯", c: 9, d: "特殊·仪式 | 需命匣与极端庞大的死魂。将自身转化为巫妖：免疫老化/疾病/毒素/常规即死。肉身被毁即可在数日后于命匣处复生。代价：受圣光属性攻击承受双倍伤害；且常规治愈卷轴、药剂与神术对其产生等量真实伤害效果而非治疗" },
                { lvl: 19, n: "死神的窃名者", c: 10, d: "[被动] 生命裁定权柄。R100尺内所有陷入濒死（HP<0）的单位，不再进行死亡豁免投骰，其生（以1HP稳定）或死（直接斩杀并转化为死亡骑士）由法师作为自由行动判定（对拥有传说命格及神话阶的目标强制无效）。1次/日，允许无MP与无动作施放基础术式【灵魂剥离】" }
            ],
            "召唤师": [
                { lvl: 1, n: "元素精灵召唤", c: 1, d: "MP3 | 召唤低阶元素精灵（火/水/风/土选一），HP=等级×6，攻击判定使用智力修正，伤害1d6对应元素" },
                { lvl: 1, n: "临时缔约", c: 1, d: "MP2 | 与非敌对的平阶或低阶魔兽建立临时契约使其协同作战。进行魅力查验，若目标等阶高于自身，检定直接失败" },
                { lvl: 1, n: "基础驱散", c: 1, d: "MP2 | 尝试切断异界位面锚点。对抗检定：智力 vs 目标感知/魅力取高。若目标高出自身一阶则享有绝对优势，高出两阶则本技能失效" },
                { lvl: 1, n: "召唤师之语", c: 1, d: "[被动] 跨语言与异界非人类存在沟通时，魅力检定获得固定+2修正" },
                { lvl: 3, n: "中阶精灵指引", c: 2, d: "MP6 | 召唤中阶元素精灵，HP基础值提升至15，伤害升级为2d6，附带单一元素特殊能力（如燃烧、减速）" },
                { lvl: 3, n: "位面嗅觉", c: 2, d: "MP2 | 感知周围位面壁垒薄弱处。智力DC15可发现隐藏传送门或被遮蔽的裂隙" },
                { lvl: 3, n: "双重并锚", c: 2, d: "[被动] 解锁维持第二只召唤物的能力（上限为2），但两只召唤物造成的伤害均下调一档骰子" },
                { lvl: 5, n: "超凡召唤", c: 3, d: "MP10 | 撕开位面召唤超凡阶存在。魅力检定DC16，失败则召唤物无差别攻击距离最近的生物，且施法者陷入短时精神力竭" },
                { lvl: 5, n: "越阶恶魔契约", c: 3, d: "MP12 | 支付自身最大HP的10%作为血契代价，尝试召唤一名必定高出自身一阶的深渊存在服役。每轮需重新进行魅力对抗，脱控后果极度致命" },
                { lvl: 5, n: "固定通道", c: 3, d: "MP8 | 构建一个能维持三分钟的小型稳定位面信标，允许施法者及友方单位在视距内进行单向跃迁" },
                { lvl: 7, n: "空间互换", c: 4, d: "MP8 | 与任意拥有锚点的友方召唤物瞬间交换位置，2次/战斗" },
                { lvl: 7, n: "深度契约锁链", c: 4, d: "[被动] 允许与一只同阶以下的召唤物建立共生锁链，其脱控概率降至极低，且不计入并锚上限" },
                { lvl: 7, n: "次元排斥", c: 4, d: "MP10 | 指定单体进行魅力豁免。失败则被半放逐至虚空间隙，持续1d4轮，期间无法攻击与被攻击" },
                { lvl: 9, n: "高阶精灵王降世", c: 5, d: "MP15 | 召唤元素精灵王，HP=施法者等级×10，伤害3d6。落地时触发半径20尺的对应元素地形效果" },
                { lvl: 9, n: "群体强制锚除", c: 5, d: "MP12 | 范围40尺强效驱散。所有召唤生物需通过魅力豁免(DC8+施法者智力修正+熟练加值)，失败即遣返并承受2d6力场反噬伤害" },
                { lvl: 9, n: "位面锚定定序", c: 5, d: "MP6 | 将临时位面通道或裂隙加固，使其存续状态稳定至下一次长休结束" },
                { lvl: 11, n: "精英存在降临", c: 6, d: "MP20 | 尝试召唤精英阶异界存在。需要高阶魔兽素材作为媒介，持续5轮。成功后施法者该日所有豁免检定-2" },
                { lvl: 11, n: "血肉融合", c: 6, d: "MP8 | 与固定链接的召唤物短时间融合，取双方最高属性值作为基础，保留施法能力，持续3轮。解体后SP清零" },
                { lvl: 11, n: "重力与空间撕裂", c: 6, d: "MP10 | 60尺直线。撕裂空间结构造成4d10+智力修正的真实力场伤害，无视常规物理护甲" },
                { lvl: 13, n: "从者复格军团", c: 7, d: "MP18 | 消耗全部多重并锚上限，召唤施法者智力修正个(最少2)低一等阶的存在。它们共享召唤师目前的抗性数据" },
                { lvl: 13, n: "绝对空间封锁", c: 7, d: "MP12 | 50尺半径结界展开。区域内禁止一切瞬移、传送和召唤行为。持续至施法者放弃专注" },
                { lvl: 15, n: "虚空囚牢", c: 8, d: "MP15 | 单体极致放逐。目标魅力豁免DC20。失败将被彻底封印于异次元，直到施法者死亡、主动解除，或目标凭借破坏位面的绝对战力从内部打破" },
                { lvl: 15, n: "本源回流", c: 8, d: "[被动] 每次召唤物被有效遣散或击杀时，召唤师强制恢复消耗MP值的20%（向上取整）" },
                { lvl: 17, n: "史诗投影·真名召唤", c: 9, d: "MP25 | 1次/日。献祭极度稀有的核心素材，投影一只曾被召唤师击杀或驯服过的史诗级灾兽虚影服役3轮。降临时触发区域绝对压制，召唤结束后召唤师进入长休前无法驱除的力竭状态" },
                { lvl: 17, n: "微型半位面", c: 9, d: "[被动] 利用魔力切割出仅供自身及死物进出的微型空间（等同于高级储物空间），绝对静止" },
                { lvl: 19, n: "万界之门", c: 10, d: "[被动] 终极空间解析。所有涉及跨位面的技能MP消耗永久减半（最低1点）。单次战斗内空间互换无次数限制。开启通道的施法延迟减免至瞬境" }
            ],
            "圣光法师": [
                { lvl: 1, n: "治愈术", c: 1, d: "MP2 | [动作] 接触目标。引导秩序魔力，目标恢复1d8+智力修正HP" },
                { lvl: 1, n: "圣光弹", c: 1, d: "MP2 | [动作] R60尺魔法远程攻击。对不死生物造成1d10光耀伤害；活体目标伤害减半且不产生穿透性伤口" },
                { lvl: 1, n: "净化", c: 1, d: "MP2 | [动作] 接触目标。强制驱散轻度中毒/低等疫病/超凡阶以下的虚弱诅咒" },
                { lvl: 1, n: "光盾", c: 1, d: "MP2 | [反应] 在遭击前瞬间展开光属性能量盾，防御值临时+2，持续1轮" },
                { lvl: 3, n: "群体治愈", c: 2, d: "MP5 | [动作] R15尺内施法者指定的友军均恢复2d6+智力修正的HP" },
                { lvl: 3, n: "圣光屏障", c: 2, d: "MP5 | [动作] 构筑宽20尺高10尺光墙。不死生物接触即被弹开；活体穿越时须承受1d8光耀灼烧伤害。持续轮数=智力修正" },
                { lvl: 3, n: "净化进阶", c: 2, d: "MP4 | [动作] 功能覆盖扩展。可强行剥离中等诅咒、深度神经毒素及初级魔潮精神污染" },
                { lvl: 3, n: "光跃", c: 2, d: "MP3 | [附赠动作] 施法者将自身物质结构短暂光化，直线位移至R60尺内任一无障碍落点" },
                { lvl: 5, n: "再生术", c: 3, d: "MP7 | [动作] 对目标注入高密度修复指令。接下来3轮内，目标每轮开始自动恢复2d6 HP。在持续期间如对接断面可接续断指/断肢" },
                { lvl: 5, n: "审判之光", c: 3, d: "MP8 | [动作] 指定R60尺内定位。降下光柱，判定范围内所有单位敏捷豁免DC14，失败对不死生物6d6光耀/活体3d6光耀，成功减半" },
                { lvl: 5, n: "净化领域", c: 3, d: "MP7 | [动作] R20尺环境压制场，持续3轮。区域内游离毒气与魔潮微粒被中和；不死生物每轮开始自动承受1d6灼烧伤害" },
                { lvl: 5, n: "圣光赋甲", c: 3, d: "MP5 | [动作] 接触友军。目标防御值+2，且任何对其发动近战攻击的活物会受到1d4光耀反伤。持续1分钟" },
                { lvl: 7, n: "群体再生", c: 4, d: "MP12 | [动作] 将【再生术】效果广域化散布至R20尺内所选友军。每目标每轮恢复2d6 HP，持续3轮" },
                { lvl: 7, n: "圣域", c: 4, d: "MP15 | [动作] 展开绝对排斥结界R30尺。区域内友军免疫精英级以下的暗属性伤害和诅咒，不死生物强行穿越将每轮承受3d6真实灼烧并移速减半" },
                { lvl: 9, n: "完全再生", c: 5, d: "MP10 | [动作] 单体高阶修复。接触目标，恢复其全部HP，强行催生缺失肢体器官，并解除目标身上一切负面异常状态（魔王级神话污染除外）" },
                { lvl: 9, n: "圣光之柱", c: 5, d: "MP10 | [动作] 召唤直径R15尺巨型天基光柱打击。区域内目标敏捷豁免DC16，不死生物受8d6光耀，活体4d6。该区域残留的净化场持续3轮" },
                { lvl: 9, n: "生命链接", c: 5, d: "MP6 | [动作] 将自身最高3名友军的命轨接驳。持续10分钟。任何一人承受生命损害时，伤害将被平均分为相应等份由全体链接者协同分摊" },
                { lvl: 11, n: "光耀领域", c: 6, d: "MP12 | [动作] R30尺高能领域。友军在区域内每轮恢复2d6 HP；不死生物受3d6光耀灼烧；未达到精英阶的暗属术式弹道进入此域即行干涉消散" },
                { lvl: 11, n: "心肺复苏", c: 6, d: "MP15 | [全轮动作] 对生理机能停滞不超过1分钟且重要器官残存的遗体施放。目标以1HP复苏。代价：强行逆转因果率，施法者永久失去5点最大MP上限（无法自然长休恢复）" },
                { lvl: 11, n: "光之处刑", c: 6, d: "MP12 | [动作] 能量拘束聚焦。目标被光线笼罩持续3轮：每轮开始其需承受4d8光耀伤害（不死生物判定双倍）。若目标移动超出施法者视线则中断" },
                { lvl: 13, n: "不屈之光", c: 7, d: "MP15 | [反应] 针对刚承受致命伤导致濒死的友军。在其后5轮内，友军的HP无论受何种常规攻击最低保持为1点。限制条款：若承受单次毁坏量超过其最大HP上限的绝对斩杀（如斩首/完全碾碎），此光效强行破除并宣判目标即死" },
                { lvl: 13, n: "终极净化", c: 7, d: "MP12 | [动作] 接触法术。从微观层面剔除概念性污染，解除高等诅咒、解除深层魔潮附着侵蚀（最高清空3层）、强行剥离侵占他人躯壳的灵体附身" },
                { lvl: 15, n: "圣徒降临", c: 8, d: "MP20 | 1次/日。[大动作] R30尺内释放源质爆发。所有选定友军HP强制满溢、清除所有未达到神话阶的负面异常，并获取等于（施法者智力修正×5）的临时护盾点数" },
                { lvl: 15, n: "圣光天罚", c: 8, d: "MP18 | [动作] 单体绝对裁决。对不死生物10d8光耀/对活体5d8光耀，无法被豁免伤害减免。目标若为施法实体，其暗属性关联回路强制熔断封死5轮" },
                { lvl: 17, n: "禁忌·同律复活", c: 9, d: "MP25 | [长休仪式] 对死亡不超过24小时、头颅及躯干基本完好的遗体施法。将灵魂强扯回阳界并躯体重构。目标满HP复活。代价：法师的魔力源承受撕裂，永久失去10点最大MP上限且智力属性永久下降1点" },
                { lvl: 17, n: "圣光化身", c: 9, d: "MP20 | 1次/日。[附赠动作] 施法者躯壳物理参数清零，转化为纯净魔力光态。免疫全部无附魔物理伤害，且此状态下所有圣光术式的掷骰效果强行乘3，维持3轮" },
                { lvl: 19, n: "秩序之锚", c: 10, d: "[被动] 法师本体视作环境魔力提纯源。R50尺内友军每轮判定阶段自动回收（施法者智力修正值）的HP。施放所有Lv5及以下的单体治愈术免除MP消耗（每轮限制响应2次）。代价：将自身躯壳作为高压滤网，若遭遇环境魔力被干涉与封印的禁域（如魔王气场/绝魔结界），法师将无视任何护甲每轮逆向遭受衰弱生命穿透真伤" }
            ],
            "神官": [
                { lvl: 1, n: "祈祷", c: 1, d: "[被动] 短休恢复时额外恢复感知修正HP" },
                { lvl: 1, n: "神术基础", c: 1, d: "[被动] 根据所选神明获得两个一级神术（参考体系·神术）" },
                { lvl: 1, n: "信仰之触", c: 1, d: "MP1 | 接触目标感知其是否被诅咒或附身" },
                { lvl: 1, n: "圣徽", c: 1, d: "MP2 | 高举圣徽驱散低阶不死生物，意志豁免DC15否则无法接近" },
                { lvl: 3, n: "神术强化", c: 2, d: "[被动] 获得所选神明一个三级神术" },
                { lvl: 3, n: "引导神力", c: 2, d: "MP6 | 1次/战斗，请求神明直接干预，效果GM裁定" },
                { lvl: 3, n: "虔诚庇护", c: 2, d: "MP3 | 对一名友军施放，下次对其攻击检定劣化" },
                { lvl: 5, n: "神术精通", c: 3, d: "[被动] 获得所选神明一个五级神术" },
                { lvl: 5, n: "神罚", c: 3, d: "MP8 | 请求神明对一名敌人降下惩罚，3d8对应属性伤害，意志豁免DC18减半，2次/日" },
                { lvl: 7, n: "神降", c: 4, d: "MP15 | 1次/日，神明部分意志降临，感知修正+3，神术效果翻倍，持续3轮，结束后力竭至长休" },
                { lvl: 7, n: "神迹", c: 4, d: "特殊·1次/周 | 请求超越常规神术的奇迹，GM裁定效果" },
                { lvl: 9, n: "神术大师", c: 5, d: "[被动] 获得所选神明一个七级神术+所有已获神术效果提升50%" },
                { lvl: 9, n: "祈祷领域", c: 5, d: "MP8 | R20尺：领域内友军所有豁免+2，每轮恢复感知修正HP" },
                { lvl: 9, n: "双重引导", c: 5, d: "[被动] 引导神力可1次/短休使用" },
                { lvl: 11, n: "神威", c: 6, d: "MP10 | 请求神明显威：R30尺内所有敌人意志豁免DC20，失败者恐惧3轮+攻击劣化" },
                { lvl: 11, n: "神之代言", c: 6, d: "[被动] 可随时与所信神明进行单向通讯（祈祷）；1次/日获得神谕回应" },
                { lvl: 11, n: "高等神罚", c: 6, d: "MP12 | 神罚升级：5d8伤害，无豁免减半，2次/短休" },
                { lvl: 13, n: "神格碎片", c: 7, d: "MP15 | 1次/日，暂时获得所信神明的一项神格属性（由GM裁定具体效果，持续3轮）" },
                { lvl: 13, n: "奇迹之泉", c: 7, d: "[被动·升级] 神迹变为1次/日" },
                { lvl: 15, n: "神降强化", c: 8, d: "[被动·升级] 神降持续5轮，结束后不力竭；神术效果变为×3" },
                { lvl: 15, n: "神域展开", c: 8, d: "MP18 | 1次/日，R50尺展开所信神明的领域：具体效果由神明决定（参考体系·神术中该神明的上限描述缩小版）" },
                { lvl: 17, n: "化身", c: 9, d: "MP25 | 1次/日，成为神明在物质世界的容器：全属性修正+5，所有神术无消耗施放，持续3轮；结束后HP降至1且无法施术至长休" },
                { lvl: 17, n: "信仰之盾", c: 9, d: "[被动] 当HP降至0时，若信仰之池尚有余力，自动获得等级×5临时HP继续战斗（1次/日）" },
                { lvl: 19, n: "神使", c: 10, d: "[被动] 与神明建立永久直接链接：神术消耗减半；1次/周可请求神明的完全干预（传说级神术效果）；死亡时神明有概率直接复活你（GM裁定）" }
            ],
            "圣殿骑士": [
                { lvl: 1, n: "圣光斩", c: 1, d: "SP1+MP1 | 近战附加1d6光耀伤害（对暗属性/不死生物翻倍）" },
                { lvl: 1, n: "战礼", c: 1, d: "MP1 | 准备动作，自身一轮内攻击+1和意志豁免+1" },
                { lvl: 1, n: "甲胄亲和", c: 1, d: "[被动] 穿着重甲不产生任何施法劣化惩罚" },
                { lvl: 1, n: "躯逐", c: 1, d: "[被动] 武器对不死生物额外附加1d4光耀伤害" },
                { lvl: 3, n: "光耀审断", c: 2, d: "SP1+MP2 | 近战命中后，目标需意志豁免DC14，失败则陷入视觉致盲1轮，并承受1d4光耀额外灼烧" },
                { lvl: 3, n: "信仰光环", c: 2, d: "[被动] R10尺友军意志豁免+1" },
                { lvl: 3, n: "惩戒之盾", c: 2, d: "MP2 [反应] 受击时消耗MP抵消相当于等级×2的直接伤害，并反弹1d4光耀伤害" },
                { lvl: 3, n: "治愈之手", c: 2, d: "MP2 | 自由或动作，接触恢复2d6HP，使用次数=感知修正/日" },
                { lvl: 5, n: "圣印武器", c: 3, d: "SP2+MP3 | 武器获得短暂+1附魔并额外造成2d6光耀伤害，持续3轮" },
                { lvl: 5, n: "光环·进阶", c: 3, d: "[被动·升级] 光环范围扩大至R20尺，覆盖毒素与疾病的基础抗性" },
                { lvl: 5, n: "受难代偿", c: 3, d: "[被动] 核心机制——当MP不足时，允许以扣除当前HP（比例为1MP=3HP）的代价强行施展需要MP的技能，因此损失的HP无法通过短期医疗恢复" },
                { lvl: 7, n: "单翼投影", c: 4, d: "MP5 | 1次/日，背后展开短暂圣光翼，飞行速度40尺，持续3轮" },
                { lvl: 7, n: "宣告", c: 4, d: "SP2+MP4 | 对单体发动神术压制，意志DC16，失败则下一回合针对其的第一次攻击必中且必定暴击" },
                { lvl: 9, n: "圣印同化", c: 5, d: "[被动·升级] 圣印武器变为常驻，光耀额外伤害提升至3d6" },
                { lvl: 9, n: "破邪爆发", c: 5, d: "SP3+MP6 | R15尺圣光扫荡：友军恢复3d6HP，敌对深渊/不死承伤3d8光耀并退避" },
                { lvl: 11, n: "殉道者之血", c: 6, d: "[被动] HP低于30%时：力量与感知检定+3，忽视所有非致命部位剧痛限制，直至脱战" },
                { lvl: 11, n: "圣域", c: 6, d: "[被动·升级] 光环内友军防御值+2，每轮开始时自动恢复1点HP" },
                { lvl: 13, n: "巨剑神罚", c: 7, d: "SP5+MP8 | 聚力释放一次R30尺直线斩击，造成6d8光耀伤害。低阶不死生物HP低于30%被命中直接化为灰烬" },
                { lvl: 13, n: "神圣不从", c: 7, d: "[被动] 单次承受致命伤害时强制锁血在1点，并立即向周围散发一阵10尺的神圣眩光（短休恢复限制1次/次）" },
                { lvl: 15, n: "圣降审判", c: 8, d: "SP6+MP10 | 1次/日。发动终极裁决：目标意志豁免DC20。大失败则被圣光湮灭当前躯体；失败承受8d8光耀；成功承受半伤。无法对神话层级及以上目标产生直接湮灭效果" },
                { lvl: 15, n: "庇护铠甲", c: 8, d: "[被动] 基础防御值永久+3，暗系抗性提升为减半" },
                { lvl: 17, n: "六翼完全降灵", c: 9, d: "SP8+MP15 | 1次/月。召唤索利昂的直接投影附身：飞行100尺，武器打击视为绝对真伤（无视抗性），近身战判定全时优势，持续5轮。结束后本人陷入一天力竭状态" },
                { lvl: 19, n: "神眷者光辉", c: 10, d: "[被动] 不再需消耗资源即可施展Lv1与Lv3级所有技能。每天1次，周围R40尺内如有友军遭受死亡打击，可献祭自身所有剩余MP，强行将其濒死躯体构筑至50%血量重返战场。" }
            ],
            "魔剑士": [
                { lvl: 1, n: "元素附魔", c: 1, d: "SP1+MP2 | 武器附着火/冰/雷选一，额外1d4元素伤害，持续3轮" },
                { lvl: 1, n: "魔刃投掷", c: 1, d: "MP2 | R30尺，1d8+智力修正力场" },
                { lvl: 1, n: "战斗施法", c: 1, d: "[被动] 穿轻甲和中甲施法不受影响" },
                { lvl: 1, n: "魔法武器", c: 1, d: "[被动] 武器在战斗中视为魔法武器，穿透非魔法抗性" },
                { lvl: 3, n: "元素附魔强化", c: 2, d: "[被动·升级] 元素伤害提升至2d4，可同时附着两种元素" },
                { lvl: 3, n: "闪烁突刺", c: 2, d: "SP2+MP3 | 瞬移至R30尺内目标身旁+一次近战攻击，攻击优势" },
                { lvl: 3, n: "魔力护盾", c: 2, d: "MP2 [反应] 抵消一次攻击部分伤害（减伤=智力修正×2）" },
                { lvl: 3, n: "元素爆裂", c: 2, d: "SP2+MP2 | 近战命中后引爆附着元素，附加2d6元素伤害，引爆后附魔结束" },
                { lvl: 5, n: "元素武器大师", c: 3, d: "[被动·升级] 元素伤害提升至2d6，可同时附着三种元素" },
                { lvl: 5, n: "魔刃风暴", c: 3, d: "SP3+MP6 | 自身为中心R15尺环形元素斩，武器伤害+2d8元素伤害" },
                { lvl: 5, n: "闪现连击", c: 3, d: "[被动·升级] 闪烁突刺后可再进行一次额外攻击" },
                { lvl: 7, n: "元素化身斩", c: 4, d: "SP4+MP10 | 全部附魔集中一击释放，武器伤害+6d8元素伤害，使用后需重新附魔" },
                { lvl: 7, n: "剑域", c: 4, d: "SP3+MP8 | R20尺领域，自身全属性修正+1，敌人移动减半" },
                { lvl: 9, n: "四元素同附", c: 5, d: "[被动·升级] 可同时附着火/冰/雷/风四种元素" },
                { lvl: 9, n: "次元斩", c: 5, d: "SP4+MP6 | 斩击空间本身：R30尺直线不可回避不可格挡3d10力场+对应附魔元素伤害" },
                { lvl: 9, n: "魔力爆甲", c: 5, d: "MP5 [反应] 受击时引爆身上魔力护盾反击：对攻击者造成2d8力场伤害+击退10尺" },
                { lvl: 11, n: "剑域强化", c: 6, d: "[被动·升级] 剑域效果变为：全属性修正+2，敌人移速归零（力量豁免DC20挣脱），友军攻击+1" },
                { lvl: 11, n: "瞬闪连斩", c: 6, d: "SP4+MP6 | 瞬间在R30尺内斩击至多智力修正个目标，对每个目标各进行一次攻击" },
                { lvl: 11, n: "元素霸体", c: 6, d: "[被动] 对所有已附着元素获得50%抗性" },
                { lvl: 13, n: "魔剑领域", c: 7, d: "SP5+MP12 | R30尺领域：在领域内，近战斩击的物理判定延伸至空间每一个角落（无需接触即可命中），元素附魔伤害基础骰变为3d8" },
                { lvl: 13, n: "终焉元素斩", c: 7, d: "SP6+MP15 | 抽空当前武器上的全部元素附魔进行一击：武器伤害+10d6混合元素爆破，产生R15尺冲击波。使用后武器承受极高热量/冻能，3轮内无法再次附魔" },
                { lvl: 15, n: "回路共鸣", c: 8, d: "[被动] 武器与自身魔力回路实现完美闭环。你的法术攻击检定叠加至物理命中上；当你打出物理暴击时，空间魔力被撕裂，你下一次释放的任何技能MP消耗直接减免5点" },
                { lvl: 15, n: "虚空之剑", c: 8, d: "SP8+MP10 | 纯魔力凝聚。一柄替代原武器的力场巨剑：造成3d12力场伤害，无视一切常规物理抗性与护盾。持续3轮" },
                { lvl: 17, n: "千刃解构界阵", c: 9, d: "SP10+MP20 | 1次/日，以自身魔力构建临时专属位面：R50尺内半空生成大量元素剑刃群，每轮自动对区域内所有非友方单位投射2次打击（每次2d8+元素伤害），维持5轮" },
                { lvl: 17, n: "因果切断", c: 9, d: "SP12+MP15 | 1次/日，斩击锁定存在概念本身。要求目标体质豁免DC25。失败则当前HP减半。法则限制：对传说级/神话级目标施展时，豁免失败仅承受自身10%最大HP的等效真实法术伤害" },
                { lvl: 19, n: "魔力剑神", c: 10, d: "[被动] 元素附魔转为回路底层的本能常驻化（从此无消耗、无时限）；使用普通攻击时，可消耗附赠动作追加（智力修正÷2，向上取整）次数的光影追击；每次命中必然附加4d6的无衰减混合元素伤害" }
            ],
            "药剂师": [
                { lvl: 1, n: "基础炼药", c: 1, d: "素材消耗 | 可炼制基础药剂——初级治疗药剂(等值5铜盾基础草药/恢复1d8HP)，解毒剂(等值3铜盾中和剂/解除一阶魔兽级中毒)，烟雾弹(等值5铜盾硫石/R10尺浓烟3轮)" },
                { lvl: 1, n: "素材辨识", c: 1, d: "[被动] 辨识主大陆常见药草和一至二阶魔兽素材时，智力检定优势" },
                { lvl: 1, n: "涂毒工艺", c: 1, d: "已制毒药 | 用附赠动作给武器涂毒，命中后目标体质豁免DC12，失败则陷入中毒" },
                { lvl: 1, n: "战场急救", c: 1, d: "[被动] 稳定濒死队友的感知(医药)检定自动成功" },
                { lvl: 3, n: "进阶炼药", c: 2, d: "素材消耗 | 可炼制进阶药剂——中级治疗药剂(需低阶魔兽血/等值3银盾/恢复3d6HP)，魔力稳定剂(需魔晶粉/等值5银盾/恢复1d4+智力修正MP)，狂化燃血剂(需狂暴兽肾上腺素/持续3轮力量+2伤害+1/结束后1级力竭)，火油瓶(等值2银盾烈性油脂/R10尺燃烧每轮1d6火焰3轮)" },
                { lvl: 3, n: "萃毒精制", c: 2, d: "[被动·升级] 你的炼金毒素渗透力更强，涂毒豁免DC提升至14" },
                { lvl: 3, n: "战地速调", c: 2, d: "SP2 | 战斗中消耗一个动作，利用随身包裹瞬间强行调制一剂基础级药剂" },
                { lvl: 5, n: "高等炼药", c: 3, d: "素材消耗 | 可炼制高级药剂——高级治疗药剂(需三阶魔兽精华/等值2金盾/恢复5d6HP)，回路超载液(需高纯度魔核/等值8金盾/瞬间恢复大量MP但一小时内最大HP减半)，白银灵药(需精灵地界特产/等值15金盾/恢复5d6HP+解除一切深层疾病与高阶毒素)，粗制魔潮净化液(需潮息带变异芯草/等值5金盾/抵消并清除1层轻度魔潮污染)" },
                { lvl: 5, n: "猛毒大师", c: 3, d: "[被动·升级] 制毒带有腐蚀阻断效果，豁免DC=16。中毒者无法获得普通治疗回血" },
                { lvl: 5, n: "雾化扩散", c: 3, d: "[被动] 一瓶液态药剂/毒药摔碎后，可将触碰效果改为吸入效果，覆盖R10尺范围" },
                { lvl: 7, n: "究极拟态炼药", c: 4, d: "素材消耗 | 可炼制濒临奇迹级的药剂——假死苏生剂(需四阶灾兽级素材/吞服后3轮内HP归零时假死并在下回合初锁1点HP强制苏醒)，龙血共鸣液(需蕴含龙裔古血的奇物/体质修正+3+获得冰息喷吐范围攻击一次持续3轮)，万能血清(极稀有净化晶体/强制解析解除一切毒素/疾病/甚至部分弱等非神级诅咒)" },
                { lvl: 7, n: "应激炼成", c: 4, d: "SP4 | 1次/战斗。消耗反应动作，在敌方攻击命中前瞬间捏碎素材产生防御药雾，偏转或抵消此次部分伤害" },
                { lvl: 9, n: "特殊炼药", c: 5, d: "素材消耗 | 解锁生化变异配方——骨骼形变剂(需五阶灾兽软骨/等值5金盾/痛苦重塑骨骼外貌完美伪装另一种族1小时)，魔力折射涂层(需雾嚎析出物/等值3金盾/涂抹全身获得光学与低阶魔力探知的绝对隐形/攻击时解除)" },
                { lvl: 9, n: "速配投掷手", c: 5, d: "[被动·升级] 战场速调变为附赠动作；所有投掷类药剂射程增加20尺" },
                { lvl: 9, n: "蚀骨毒云弹", c: 5, d: "稀缺毒腺消耗 | 制造R20尺酸性毒云覆盖3轮，内部生物每轮体质DC18，失败受3d6强酸毒系穿透伤害" },
                { lvl: 11, n: "禁断体质改造药", c: 6, d: "必须在长休且安全环境下极度精密炼制——基因强化针(需完美四阶魔兽核心+10金盾中和液/永久提升一项属性+1/每人终生限3次)，回路扩张液(需先民遗迹高纯结晶+15金盾/永久撕裂并扩建回路/MP上限+5/每人终生限2次)" },
                { lvl: 11, n: "药理同化", c: 6, d: "[被动] 你长期接触各类毒素，体内形成抗体群，完全免疫三阶以下的任何剧毒" },
                { lvl: 11, n: "多段抛掷", c: 6, d: "[被动] 一个标准动作内，可持续投掷至多3瓶已完成封装的药剂炸弹" },
                { lvl: 13, n: "禁忌命理炼药", c: 7, d: "需史诗级稀世素材 | 触碰生物法则底线——细胞记忆回溯剂(成本极高/目标肉体强行拉扯回10秒前的受损前状态/仅限物理HP与非断肢创伤/法力不回溯/承受巨大神经撕裂痛楚)，灵魂锚定剂(死灵学派关联产物/注入濒死者体内将即将消散的灵魂强制栓在残破肉壳上6小时/争取高阶神术救援时间)" },
                { lvl: 13, n: "药效激化", c: 7, d: "[被动] 你制作的任何恢复药剂或伤害毒素，其骰数结果默认取最高基础值的一半为保底" },
                { lvl: 15, n: "赤成石结晶", c: 8, d: "特殊·长周期项目 | 需耗时数月并提炼无数高阶魔兽精血：炼制出能欺代世界规则的残缺物‘赤成石’。可作为任何高级甚至奇迹配方的万能替代素材池" },
                { lvl: 15, n: "漫天骤雨", c: 8, d: "SP6 | 1次/战斗。消耗一整个动作，同时将带在身上的至多6瓶炸弹或药剂以抛物线网状轰击不同区域" },
                { lvl: 17, n: "万物皆药", c: 9, d: "[被动] 你对物质本质的解析达到顶点。只要有大量基础元素，就算缺少特定配方材料，也可强行用赤成石的干涉原理完成七成效力的替代品" },
                { lvl: 17, n: "返魂秘药", c: 9, d: "需传说级素材+赤成石 | 极危禁忌。使一名死亡不超过24小时、灵魂未被彻底湮灭的目标苏醒。肉体重筑的剥离感会导致受救者永久扣除一点随机主属性" },
                { lvl: 19, n: "真理冠冕", c: 10, d: "[被动] 战地速调变为无限次/且不耗SP（只要材料充沛）；你的成品药剂持续时间翻倍；你可用神话级素材提炼出‘纯化之躯’——饮用者肉体端粒停止磨损不再衰老，但回路永久定型，从此无法再获得任何提升与升级。" }
            ],
            "魔导技师": [
                { lvl: 1, n: "装置操作", c: 1, d: "[被动] 熟练使用帝国量产魔导炮/通讯器，相关智力操作检定+1" },
                { lvl: 1, n: "构装体基础", c: 1, d: "MP2 | [动作] 可运用随身工具对处于视线内的微型构装体进行基础指令覆写或提供1d6点应急修复" },
                { lvl: 1, n: "回路诊断", c: 1, d: "MP1 | [动作] 扫描机械故障及符文断点，智力检定DC12，成功则找准弱点或修补方案" },
                { lvl: 1, n: "储能维系", c: 1, d: "MP3 | [仪式·10分钟] 为枯竭的魔导储能晶体进行缓慢充能，恢复至日常运作水平" },
                { lvl: 3, n: "构装改造", c: 2, d: "MP4+基础素材 | [脱战作业] 为普通构装体焊入插槽，临时提升其护甲+1或移速+10尺" },
                { lvl: 3, n: "武器精通", c: 2, d: "[被动] 使用任何带有明装魔导模块的武器时，攻击检定获得+2熟练纠正" },
                { lvl: 3, n: "法阵劫持", c: 2, d: "MP3 | [动作] 尝试破译或干扰通讯法阵频段，窃听加密信息需进行智力检定对抗" },
                { lvl: 3, n: "短路过载", c: 2, d: "MP4 | [附赠动作] 限界解除。使一台受控装置本轮内输出效果/伤害翻倍，回合结束后该装置直接报废停机，需长休大修" },
                { lvl: 5, n: "制造·猎兵", c: 3, d: "MP8+20金盾素材 | [长休作业] 利用废铁与低阶魔核，拼装一台HP=技师等级×5的自走中级构装体" },
                { lvl: 5, n: "炮术专精", c: 3, d: "[被动] 亲手校准的魔导炮类武器射击掩体目标时获得检定优势，且命中额外追加1d6爆破伤害" },
                { lvl: 5, n: "飞艇驾驳", c: 3, d: "[被动] 能够独立操控魔导飞艇的主控舵与浮空符文组，恶劣天气下飞行检定优势" },
                { lvl: 5, n: "布设炮塔", c: 3, d: "MP6+10金盾素材 | [动作] 迅速抛出折叠机括。部署一台HP 30、射程60尺、每轮自动对最近敌方输出1d10穿刺伤害的自动防御塔。运转5轮后弹药耗尽" },
                { lvl: 7, n: "制造·巨像", c: 4, d: "MP12+100金盾精钢及中阶魔核 | [多日工程] 打造大型守卫巨像。拥有独立行动轮次，作为坚固的肉盾存续" },
                { lvl: 7, n: "并联网路", c: 4, d: "MP8 | [动作] 强行统御乱序频段。允许在同一回合内指令并发，使至多3台构装装置同时执行攻击动作而不会互相干扰" },
                { lvl: 7, n: "中枢指挥", c: 4, d: "特殊 | [被动] 当身处飞艇或移动平台上时，对该载具上的所有内置武器系统的填装与激发速度翻倍" },
                { lvl: 9, n: "制造·高阶", c: 5, d: "MP10+珍稀合金与高阶血核 | [多日工程] 组装致命构装体。HP=技师等级×10，内置武装攻击力2d10力场，自带护盾触发器" },
                { lvl: 9, n: "过载散热", c: 5, d: "[被动·升级] 过载技能不再导致立刻报废，效果持续至多3轮，之后装置进入强制冷却休眠1小时" },
                { lvl: 9, n: "魔导外骨骼", c: 5, d: "MP6+特种装甲 | [环境准备] 披挂外装甲。力量修正额外+2，防御值+3，但在潜行或精密敏捷动作时检定直接劣化" },
                { lvl: 11, n: "自律军团", c: 6, d: "[被动] 你的神经中枢化为基站。不再受限于动作，可同时维系（智力修正）台构装体的逻辑连接底座" },
                { lvl: 11, n: "武装附魔", c: 6, d: "MP8+模组组件 | [短休作业] 为冷兵器死铆魔导输出口。攻击命中额外造成2d6力场冲击，但每次斩击消耗微量魔晶储备" },
                { lvl: 11, n: "全景操控", c: 6, d: "[被动] 共享所有已链接构装体的视听感官探头，不再受迷雾与墙壁的视距阻挡" },
                { lvl: 13, n: "攻城重器", c: 7, d: "MP15+500金盾原料及稀有驱动带 | [极长项目] 组装攻城级移动炮台。主炮射程200尺，单发伤害6d10力场，填装极慢且极易引来空袭" },
                { lvl: 13, n: "舰载系统", c: 7, d: "特殊 | [被动] 获取向常规飞艇增设备用护盾组及副炮列阵的技术权限，但将导致飞艇航速极度减缓" },
                { lvl: 15, n: "人形兵器·解放", c: 8, d: "MP12 | [动作] 全装甲着装协议。将自身嵌合进战甲。飞行速60尺，防御力临时+5，全火力输出模块激活。持续10轮或直至动力源（通常为一枚完好的高阶魔晶）熔毁粉碎" },
                { lvl: 15, n: "自律AI化", c: 8, d: "[被动] 脱离人工死板牵引。麾下所有高阶及以上构装体获得类人级战术响应智能" },
                { lvl: 17, n: "移动堡垒", c: 9, d: "特殊 | [经年工程] 仅需解决造价极限（需数万金盾级资源），可将一艘主力舰改换为具有时钟塔同等结界量级的私人空天移动工坊" },
                { lvl: 17, n: "先民逆向", c: 9, d: "[被动] 触及禁区核心。面对莫尔加纳古老且致命的先民机械时，拥有40%基础概率在不触发自爆的前提下拆解并学习其微观符文布局" },
                { lvl: 19, n: "至高熔炉", c: 10, d: "[被动] 人机合一的尽头。法师可将自身血肉与魔力回路永久剥离，改造成半机械的【永久人形兵器】状态（不再消耗MP，永久维持机甲战力），但将永久失去人类的痛觉、味觉及繁衍能力。在此形态下，消耗史诗级灾兽纯核（替代一切常规材料）可单人在一周内独立手搓出一台巅峰巨像" }
            ],
            "祭司": [{ lvl: 1, n: "通灵仪式", c: 1, d: "MP2|感知环境魔力与神明指引" }, { lvl: 1, n: "战舞加护", c: 1,
                    d: "MP2|区域友军攻击+1" }, { lvl: 1, n: "血祭治愈", c: 1, d: "MP3|消耗魔兽/敌人尸骸恢复2d8" },
                { lvl: 1, n: "图腾共鸣", c: 1, d: "MP2|防+2" }, { lvl: 3, n: "大地脉动", c: 2,
                    d: "MP4|震击地面造成周围敌方倒地" }, { lvl: 3, n: "狂热降力", c: 2,
                    d: "MP5|将神力降于友军，力量+2持续3轮" }, { lvl: 3, n: "自然亲和", c: 2, d: "驱使低阶野生动植物辅助" },
                { lvl: 3, n: "毒素抵抗", c: 2, d: "队伍毒素豁免优势" }, { lvl: 5, n: "远古呼唤", c: 3,
                    d: "MP8|召唤祖灵或图腾兽协助战斗" }, { lvl: 5, n: "太阳之矛", c: 3,
                    d: "MP6|投射烈日长矛造成4d6光耀/火焰伤" }, { lvl: 5, n: "大地同化", c: 3,
                    d: "MP7|化身泥岩状态免疫物理暴击" }, { lvl: 7, n: "神明代行", c: 4,
                    d: "MP15|完全进入出神状态，施法瞬发且无视抗性" }, { lvl: 7, n: "原始灾变", c: 4,
                    d: "MP12|引发局部地形毁灭性重塑" }
            ],
            "战士(乌尔坎)": [
                { lvl: 1, n: "丛林猎王", c: 1, d: "[被动] 处于密林/沼泽/泥泞环境中时，无视地形减速，且近战攻击检定+1" },
                { lvl: 1, n: "投掷异禀", c: 1, d: "[被动] 使用标枪/战斧等投掷武器时，有效射程提升50%，伤害判定+2" },
                { lvl: 1, n: "骨甲磨合", c: 1, d: "[被动] 穿戴骨甲/藤甲/兽皮等天然非金属防具时，将敏捷修正的额外一半（向下取整）也计入防御值" },
                { lvl: 1, n: "泥泞伏击", c: 1, d: "SP2 | 利用地貌掩护发动的首击。成功命中额外造成1d8撕裂伤害" },
                { lvl: 3, n: "巨兽搏杀", c: 2, d: "[被动] 对体型属于【中型】以上的魔兽/敌人进行力量判定与攻击检定时，获得优势" },
                { lvl: 3, n: "倒刺投掷", c: 2, d: "SP3 | 投掷出特制倒刺武器：命中后目标体质豁免DC14，失败陷入持续流血（每轮1d4伤害），直到包扎" },
                { lvl: 3, n: "野性代谢", c: 2, d: "[被动] 短休时的基础恢复量额外+3，对普通环境毒素体质豁免优势" },
                { lvl: 3, n: "蛮兽冲撞", c: 2, d: "SP2 | 用肩部全速撞击目标。目标力量豁免(DC=你的攻击检定总值)，失败被击退10尺并陷入迟缓" },
                { lvl: 5, n: "食物链顶端", c: 3, d: "[被动] 面对【兽型/鳞型】魔兽时，近战及投掷伤害骰自动取高半区" },
                { lvl: 5, n: "连环掷", c: 3, d: "SP5 | 标准动作：一回合内对着至多两个目标，连续投出三把中轻型投掷武器" },
                { lvl: 5, n: "淬毒技艺", c: 3, d: "[被动] 近战武器若涂抹沼泽萃取毒液，暴击时毒素生效检定DC强行+2" },
                { lvl: 7, n: "祖灵血脉", c: 4, d: "[被动] 力量加值永久额外+1。重型及两手武器近战伤害判定额外+1d6" },
                { lvl: 7, n: "狂野狩猎", c: 4, d: "SP3 [反应] 用近战或投掷击杀敌人后，可立刻激发部分余力，进行一次最多15尺的移动与额外附赠攻击" },
                { lvl: 9, n: "裂地践踏", c: 5, d: "SP6 | 用重武器或双脚暴烈重砸地面：R15尺内所有目标受到3d8钝击伤害，敏捷豁免DC(8+体力修正+熟练)失败则被强行震倒" },
                { lvl: 9, n: "战群鼓舞", c: 5, d: "SP6 | 发出战吼。赋予15尺内所有能够听见你声音的盟友减伤状态（减免量等于你的体质修正），持续3轮。不耗专注，但离开范围失效" },
                { lvl: 11, n: "血祭·碎骨击", c: 6, d: "消耗自身HP（最多至15点）| 强行让部分肌肉撕裂以获取超额动能：本次攻击额外附带消耗量×2的真实伤害。若击败目标且战斗结束，进入1级力竭状态" },
                { lvl: 11, n: "厚重骨甲", c: 6, d: "[被动] 穿戴经过特殊处理的骨制防具时，将敌方普通物理暴击降格为常规命中（不翻倍）" },
                { lvl: 13, n: "血灵本能", c: 7, d: "[被动] 杀戮本能：战斗中每亲手毙命一个同阶或以上敌人，下一次命中伤害判定自动多投1个同级伤害骰（最高连杀叠3次）。挥空或战斗结束清零" },
                { lvl: 15, n: "祖灵死缚", c: 8, d: "SP10 | 1次/日。激发人体抗压潜能：阻断痛觉并强行锁住大量伤血。立刻获得3d10+10的临时HP，解除定身与流血状态；临时HP耗尽前，力量豁免必定成功" },
                { lvl: 17, n: "沉星陨掷", c: 9, d: "SP15 | 1次/日。赌上手臂脱臼的极限蓄力投掷：R100尺直线音爆贯穿。对路径上所有存在构体造成 6d10+力量修正×3 的巨额工程贯穿破坏。非史诗级低劣装甲将被此击直接粉碎，且敏捷极高的目标仅能豁免一半伤害" },
                { lvl: 19, n: "古陆震龙", c: 10, d: "SP20 | 1次/日，进入长达1分钟的图腾物理极意状态：只要双脚站在泥土/岩石大地上，力量检定必定按最大值结算。每次命中必然对目标附带『击退』与『装甲开裂』效果。此状态结束后，当前HP直接减半，双手陷入短暂停摆的肌肉痉挛" }
            ],
            "狂战士(乌尔坎)": [
                { lvl: 1, n: "血脉狂暴", c: 1, d: "SP4 [附赠] 力量+2防-2，攻击附带1d4流血伤" },
                { lvl: 1, n: "痛觉迟钝", c: 1, d: "[被动] 狂暴中承受伤害减去体质修正" },
                { lvl: 1, n: "野兽威压", c: 1, d: "[被动] 魅力威吓检定优势" },
                { lvl: 1, n: "赤身战法", c: 1, d: "[被动] 不穿甲时防御值=10+敏捷修正+力量修正" },
                { lvl: 3, n: "嗜血连击", c: 2, d: "[被动] 对流血目标攻击检定+2" },
                { lvl: 3, n: "死亡咆哮", c: 2, d: "SP3 | 恐吓周围敌人，意志豁免失败则逃跑" },
                { lvl: 3, n: "血祭图腾", c: 2, d: "[被动] 每次受击积攒狂怒，释放造成高额伤害" },
                { lvl: 3, n: "断肢再生", c: 2, d: "[被动] 长休可缓慢再生严重创伤" },
                { lvl: 5, n: "灾厄狂暴", c: 3, d: "[被动] HP越低伤害越高，最高+3d6" },
                { lvl: 5, n: "碎骨重击", c: 3, d: "SP4 | 暴击时摧毁目标部分护甲" },
                { lvl: 5, n: "大地震怒", c: 3, d: "SP3 | 跃起砸地造成范围钝击" },
                { lvl: 7, n: "原始战神", c: 4, d: "[被动] 狂暴状态下体型倍增，无视一切控制技能" },
                { lvl: 7, n: "不死兽性", c: 4, d: "[被动] HP归零后立即恢复全满，但狂暴结束后直接进入濒死" },
                { lvl: 9, n: "死斗领域", c: 5, d: "SP6 | 锁定15尺内单一目标，双方无法脱离该范围直到一方倒地，期间你对其伤害+1d8" },
                { lvl: 9, n: "血气爆发", c: 5, d: "SP6 | 消耗自身当前HP的10%，对周边10尺所有敌人造成等额物理伤害并击退5尺" },
                { lvl: 11, n: "蛮荒暴君", c: 6, d: "[被动] 狂暴期间免疫恐惧、魅惑与束缚状态，且移速+10尺" },
                { lvl: 11, n: "肢体残毁", c: 6, d: "SP8 | 强力重击，命中后目标体质豁免DC16，失败则随机一项肢体残废（影响持武或移动），直到长休" },
                { lvl: 13, n: "生命掠夺", c: 7, d: "[被动] 每次近战击杀同等阶或以上敌人，恢复1d12+体质修正的HP" },
                { lvl: 15, n: "无尽狂怒", c: 8, d: "[被动] 只要每轮都造成或受到伤害，狂暴状态不再有回合限制且不消耗SP" },
                { lvl: 17, n: "祖兽降临", c: 9, d: "SP15 | 1次/日，体型膨胀为大型，力量上限突破至30，每次攻击附带2d10原始狂乱伤害，持续1分钟" },
                { lvl: 19, n: "乌尔坎之怒", c: 10, d: "[被动] HP越低伤害越高（每损失10%最大HP，所有伤害骰+1），且免疫即死效果" }
            ],
            "猎手(乌尔坎)": [{ lvl: 1, n: "毒素提炼", c: 1, d: "可从丛林动植物中提取麻痹/剧毒" }, { lvl: 1, n: "吹箭精通",
                    c: 1, d: "吹箭攻击+1，无视轻甲" }, { lvl: 1, n: "泥沼伪装", c: 1, d: "泥泞环境中潜行检定绝对优势" },
                { lvl: 1, n: "巨蜥伙伴", c: 1, d: "获得一只乌尔坎本土巨蜥战宠" }, { lvl: 3, n: "致命陷坑", c: 2,
                    d: "SP2|布置带毒刺的地洞陷阱" }, { lvl: 3, n: "协同狩猎", c: 2, d: "攻击被巨蜥咬住的目标时伤害+1d6" },
                { lvl: 3, n: "毒雾散布", c: 2, d: "SP3|投掷毒囊产生15尺致盲毒雾" }, { lvl: 3, n: "丛林穿行", c: 2,
                    d: "在复杂地形中移动速度不受影响" }, { lvl: 5, n: "无声猎杀", c: 3, d: "潜行状态下首击造成瘫痪效果" },
                { lvl: 5, n: "巨蜥狂化", c: 3, d: "SP4|战宠体型增大，获得喷吐酸液能力" }, { lvl: 5, n: "千重毒素", c: 3,
                    d: "毒素豁免DC提升至18" }, { lvl: 7, n: "大蛇之吻", c: 4, d: "SP5|吹箭暴击范围扩大至17-20，且暴击附带即死判定" },
                { lvl: 7, n: "雨林主宰", c: 4, d: "在自然环境中获得全方位环境感知，无法被偷袭" }
            ],
            "德鲁伊": [
                { lvl: 1, n: "自然感知", c: 1, d: "[被动] 感知半径30尺内所有植物与动物的位置和状态；野外生存检定+2" },
                { lvl: 1, n: "荆棘射击", c: 1, d: "MP2 | R60尺单体，1d8+智力修正穿刺伤害；周围5尺有活体植物时+1d4" },
                { lvl: 1, n: "治愈之芽", c: 1, d: "MP3 | 接触单体，恢复1d8+智力修正HP；对植物型生物效果翻倍" },
                { lvl: 1, n: "纠缠根系", c: 1, d: "MP2 | R30尺，半径10尺范围，力量豁免DC(10+智力修正)否则束缚1轮（无法移动，攻击劣化）；纯石质地面无效" },
                { lvl: 3, n: "毒孢释放", c: 2, d: "MP3 | 以自身为中心半径10尺，持续2轮；范围内每轮体质豁免DC(12+智力修正)，失败受1d6毒素+视觉模糊（攻击-1）；施法者免疫" },
                { lvl: 3, n: "树皮铠甲", c: 2, d: "MP3 | [附赠] 自我增益，防御值+3持续3轮；期间火焰伤害+50%" },
                { lvl: 3, n: "野性变形·初阶", c: 2, d: "MP5 | 变形为中型以下野兽（狼/鹰/豹），持续10分钟；获得该兽形移动方式与感官，物理属性替换（力量/敏捷+2~4），无法施法；HP共享" },
                { lvl: 5, n: "藤鞭风暴", c: 3, d: "MP5 | R30尺，半径20尺范围，2d8+智力修正钝击，敏捷豁免DC(13+智力修正)半伤；无植物环境不可用" },
                { lvl: 5, n: "生命虹吸", c: 3, d: "MP5 | R5尺单体，造成2d8自然伤害，施法者恢复等同伤害50%的HP；对不死伤害翻倍但不回血" },
                { lvl: 5, n: "剧毒灌注", c: 3, d: "MP4 | 接触一把武器，持续3轮；期间每次命中追加1d6毒素，目标体质豁免DC(13+智力修正)否则中毒（每轮1d4毒素，2轮）" },
                { lvl: 7, n: "大地之怒", c: 4, d: "MP8 | R40尺，半径30尺，3d8+智力修正穿刺，敏捷豁免DC(14+智力修正)半伤；区域变为困难地形3轮" },
                { lvl: 7, n: "野性变形·高阶", c: 4, d: "MP10 | 变形为大型野兽或魔兽形态（巨熊/战狼/毒蛇），持续30分钟；物理属性+4~6，获特殊攻击（如巨熊撕咬2d10+力量），获临时HP=等级×2；无法施法；1次/长休" },
                { lvl: 9, n: "林之庇护", c: 5, d: "MP7 | R30尺，半径20尺，持续3轮；范围内友方每轮恢复1d8+智力修正HP，对远程攻击防御+2" },
                { lvl: 9, n: "猛毒之域", c: 5, d: "MP8 | R30尺，半径15尺，持续4轮；范围内每轮体质豁免DC(15+智力修正)，失败受2d8毒素+中毒叠加（已中毒者追加1d8）" },
                { lvl: 9, n: "密林行者", c: 5, d: "[被动] 森林/沼泽/丛林中移速+10尺，施法检定额外+2，困难地形不影响自身；短休时MP恢复翻倍；对植物型魔兽和自然系攻击获得抗性（伤害减半）" },
                { lvl: 11, n: "万木苏醒", c: 6, d: "MP12 | R50尺，唤醒范围内树木（至少3棵），持续3轮；每棵树每轮攻击一名敌人（命中+8，2d10+4钝击），最多控制6棵；密林威力倍增，无树环境不可用" },
                { lvl: 11, n: "完全再生", c: 6, d: "MP10 | 接触单体，持续5轮；每轮自动恢复2d8+智力修正HP，可修复一处非致命肢体损伤（断指/裂骨）；不可恢复完全断肢" },
                { lvl: 11, n: "自然隐匿·高阶", c: 6, d: "[被动·升级] 有植被环境中潜行检定自动优势，察觉DC+8；可在隐匿状态下施放Lv1-Lv3层技能不打破隐身" },
                { lvl: 13, n: "万物归寂", c: 7, d: "MP14 | R40尺，半径40尺；范围内非友方感知豁免DC(16+智力修正)，失败者全属性-3持续3轮+移速减半+再生能力被压制；成功者属性-1持续1轮；对不死/构装无效；1次/长休" },
                { lvl: 13, n: "魔兽共鸣·高阶", c: 7, d: "MP8 | 对三阶以下魔兽建立临时驯服（感知对抗DC15+目标等级），成功后魔兽服从指令1小时；可维持最多2只驯服魔兽同时作战" },
                { lvl: 15, n: "大德鲁伊化身", c: 8, d: "MP18 | 1次/长休，与自然融合化为巨型自然化身（大型，高4米），持续5轮；全属性+4，防御+5，所有自然系技能消耗减半+效果翻倍，免疫毒素/恐惧，每轮自动恢复2d8HP，双重攻击（根拳3d10+力量钝击）；结束后力竭1轮" },
                { lvl: 15, n: "生态领域", c: 8, d: "MP15 | 1次/长休，R50尺展开自然领域持续5轮；领域内：友方每轮恢复智力修正HP，敌方移速减半且攻击检定-2，地面持续生长纠缠植物（进入者力量豁免DC18否则束缚）" },
                { lvl: 17, n: "原始回归", c: 9, d: "MP25 | 1次/长休，完全化为自然本身：身体消融为密林/沼泽/荆棘构成的半径30尺区域存在，持续3轮；区域内敌人每轮自动受4d10自然伤害（无豁免）+束缚+视野遮蔽；区域内友方完全隐匿+每轮恢复3d8HP；结束后HP降至1且无法施术至长休" },
                { lvl: 17, n: "生命之环", c: 9, d: "[被动] 当HP降至0时，若身处自然环境，自动吸收周围植物生命力恢复至等级×3的HP继续战斗（1次/长休）；触发后周围30尺植物枯死" },
                { lvl: 19, n: "自然之道", c: 10, d: "[被动] 与伊瑟利亚的有机生命魔力网络建立永久链接：所有自然系技能消耗减半；自然环境中HP/MP每轮自动恢复智力修正值；可感知半径一里内所有生物的位置与状态；死亡时若身处密林/沼泽，身体融入大地，7日后在最近的古树根部重生（1次/永久）" }
            ]
        };

        // ============================================================
        //  职业 / 兼职 / 等级分配 (变局模式下禁用)
        // ============================================================
        function checkLocationAndClass() {
            if (isTransmigrationLocked) return;
            var locSel = document.getElementById('cc-location');
            var locVal = locSel.value || "";
            var isUrcanLocation = locVal.indexOf("乌尔坎") !== -1;
            var isDayanLocation = locVal.indexOf("大炎龙朝") !== -1;

            var mainSel = document.getElementById('cc-class');
            var sub1Sel = document.getElementById('cc-subclass1');
            var sub2Sel = document.getElementById('cc-subclass2');

            var dayanClasses = ["炎术士", "炎祖祭司", "炎脉武士", "铁冠卫"];
            if (mainSel.value && dayanClasses.indexOf(mainSel.value) !== -1 && !isDayanLocation) {
                alert("【世界法则】大炎龙朝特有职业仅限降临在大炎龙朝境内的角色选择！已重置主职业。");
                mainSel.value = "";
            }
            for (var i = 0; i < sub1Sel.options.length; i++) {
                if (dayanClasses.indexOf(sub1Sel.options[i].value) !== -1 && !isDayanLocation && sub1Sel.value === sub1Sel.options[i].value) {
                    alert("【世界法则】兼职无法选择大炎龙朝特有职业！已重置兼职1。");
                    sub1Sel.value = "";
                    break;
                }
            }
            for (var j = 0; j < sub2Sel.options.length; j++) {
                if (dayanClasses.indexOf(sub2Sel.options[j].value) !== -1 && !isDayanLocation && sub2Sel.value === sub2Sel.options[j].value) {
                    alert("【世界法则】兼职无法选择大炎龙朝特有职业！已重置兼职2。");
                    sub2Sel.value = "";
                    break;
                }
            }

            if (mainSel.value && mainSel.value.indexOf("乌尔坎") !== -1 && !isUrcanLocation) {
                alert("【世界法则】乌尔坎特有职业仅限降临在乌尔坎大陆的角色选择！已重置主职业。");
                mainSel.value = "";
            } else if (mainSel.value === "祭司" && !isUrcanLocation) {
                alert("【世界法则】祭司为乌尔坎特有职业，仅限降临在乌尔坎大陆的角色选择！已重置主职业。");
                mainSel.value = "";
            }

            if (sub1Sel.value && sub1Sel.value.indexOf("乌尔坎") !== -1 && !isUrcanLocation) {
                alert("【世界法则】兼职无法选择乌尔坎特有职业！已重置兼职1。");
                sub1Sel.value = "";
            } else if (sub1Sel.value === "祭司" && !isUrcanLocation) {
                alert("【世界法则】祭司为乌尔坎特有职业！已重置兼职1。");
                sub1Sel.value = "";
            }

            if (sub2Sel.value && sub2Sel.value.indexOf("乌尔坎") !== -1 && !isUrcanLocation) {
                alert("【世界法则】兼职无法选择乌尔坎特有职业！已重置兼职2。");
                sub2Sel.value = "";
            } else if (sub2Sel.value === "祭司" && !isUrcanLocation) {
                alert("【世界法则】祭司为乌尔坎特有职业！已重置兼职2。");
                sub2Sel.value = "";
            }

            var totalLvl = parseInt(document.getElementById('cc-level').value) || 1;
            if (!sub1Sel.value && allocatedJobLevels.sub1 > 0) {
                allocatedJobLevels.main += allocatedJobLevels.sub1;
                allocatedJobLevels.sub1 = 0;
            }
            if (!sub2Sel.value && allocatedJobLevels.sub2 > 0) {
                allocatedJobLevels.main += allocatedJobLevels.sub2;
                allocatedJobLevels.sub2 = 0;
            }
            var currentSum = allocatedJobLevels.main + allocatedJobLevels.sub1 + allocatedJobLevels.sub2;
            if (currentSum !== totalLvl) {
                allocatedJobLevels.main = totalLvl;
                allocatedJobLevels.sub1 = 0;
                allocatedJobLevels.sub2 = 0;
            }

            updateClass();
        }

        function changeAlloc(type, delta) {
            if (isTransmigrationLocked) return;
            var totalLvl = parseInt(document.getElementById('cc-level').value) || 1;
            var nextVal = allocatedJobLevels[type] + delta;
            if (nextVal < 0) return;

            var otherSum = 0;
            if (type !== 'main') otherSum += allocatedJobLevels.main;
            if (type !== 'sub1') otherSum += allocatedJobLevels.sub1;
            if (type !== 'sub2') otherSum += allocatedJobLevels.sub2;

            if (otherSum + nextVal > totalLvl) return;

            allocatedJobLevels[type] = nextVal;
            updateClass();
        }

        function checkJobRequirements(jobName) {
            var reqBox = document.getElementById('job-requirements-display');
            var reqText = document.getElementById('job-req-text');
            if (!jobName || jobName === "无职业" || jobName === "") {
                reqBox.style.display = 'none';
                return true;
            }

            var jobData = {
                '战士':       { key: ['力量', '敏捷'], req: { '力量': 13, '敏捷': 13 }, logic: 'or' },
                '骑士':       { key: ['力量', '魅力'], req: { '力量': 13, '魅力': 12 }, logic: 'and' },
                '狂战士':     { key: ['力量', '体质'], req: { '力量': 14, '体质': 14 }, logic: 'and' },
                '猎人':       { key: ['敏捷', '感知'], req: { '敏捷': 13, '感知': 12 }, logic: 'and' },
                '斥候':       { key: ['敏捷', '智力'], req: { '敏捷': 13, '智力': 12 }, logic: 'and' },
                '塑能师':     { key: ['智力'], req: { '智力': 16 }, logic: 'and', extra: '掌握术式语言' },
                '召唤师':     { key: ['智力', '魅力'], req: { '智力': 13, '魅力': 14 }, logic: 'and', extra: '掌握术式语言' },
                '德鲁伊':     { key: ['智力', '感知'], req: { '智力': 13, '感知': 12 }, logic: 'and', extra: '施法调用有机生命系游离魔力' },
                '魔导技师':   { key: ['智力'], req: { '智力': 14 }, logic: 'and', extra: '掌握术式语言；需帝国魔导研究院或时钟塔认证' },
                '死灵法师':   { key: ['智力', '感知'], req: { '智力': 13, '感知': 13 }, logic: 'and', extra: '掌握术式语言；王国通缉/帝国需登记' },
                '圣光法师':   { key: ['智力', '感知'], req: { '智力': 13, '感知': 13 }, logic: 'and', extra: '掌握术式语言' },
                '神官':       { key: ['感知'], req: { '感知': 14 }, logic: 'and', extra: '选定一位神明信仰' },
                '圣殿骑士':   { key: ['力量', '感知'], req: { '力量': 14, '感知': 13 }, logic: 'and', extra: '信仰圣光神' },
                '魔剑士':     { key: ['力量', '智力'], req: { '力量': 13, '智力': 13 }, logic: 'and', extra: '掌握术式语言' },
                '战士[乌尔坎]': { key: ['力量'], req: { '力量': 13 }, logic: 'and' },
                '狂战士[乌尔坎]': { key: ['力量', '体质'], req: { '力量': 14, '体质': 14 }, logic: 'and' },
                '猎手[乌尔坎]': { key: ['敏捷', '感知'], req: { '敏捷': 14, '感知': 13 }, logic: 'and' },
                '祭司':       { key: ['感知', '体质'], req: { '感知': 14, '体质': 13 }, logic: 'and', extra: '必须接触过乌尔坎环境魔力' },
                '炎术士':     { key: ['智力', '体质'], req: { '智力': 14, '体质': 12 }, logic: 'and', extra: '龙血品级五品以上' },
                '炎祖祭司':   { key: ['感知', '魅力'], req: { '感知': 14, '魅力': 12 }, logic: 'and', extra: '龙血品级四品以上' },
                '炎脉武士':   { key: ['力量', '体质'], req: { '力量': 13, '体质': 14 }, logic: 'and', extra: '通过龙脉觉醒仪式' },
                '铁冠卫':     { key: ['力量', '体质'], req: { '力量': 14, '体质': 13 }, logic: 'and', extra: '通过铁冠卫军阵考核' },
                '连撞卫士':   { key: ['力量', '体质'], req: { '力量': 13, '体质': 12 }, logic: 'and' },
                '绒毛骑士':   { key: ['力量', '体质'], req: { '力量': 12, '体质': 14 }, logic: 'and' },
                '寻草射手':   { key: ['敏捷', '感知'], req: { '敏捷': 14, '感知': 13 }, logic: 'and' },
                '咩语神官':   { key: ['感知', '魅力'], req: { '感知': 14, '魅力': 13 }, logic: 'and' }
            };

            var data = jobData[jobName];
            if (!data) {
                reqBox.style.display = 'block';
                reqText.innerHTML = '<b>' + jobName + '</b> — 无特殊转职要求。';
                return true;
            }

            var extraCha = isTransmigrationLocked ? 3 : 0;
            var finalStats = {
                '力量': baseAttrs.str + raceBonus.str,
                '敏捷': baseAttrs.dex + raceBonus.dex,
                '体质': baseAttrs.con + raceBonus.con,
                '智力': baseAttrs.int + raceBonus.int,
                '感知': baseAttrs.wis + raceBonus.wis,
                '魅力': baseAttrs.cha + raceBonus.cha + extraCha
            };

            var meetsAll = true;
            var html = '<b>' + jobName + ' 转职条件</b><br>';
            html += '<span style="color:#6b4e31;">关键属性：' + data.key.join('、') + '</span><br>';

            var reqList = Object.keys(data.req);
            if (data.logic === 'or') {
                var anyMet = false;
                var details = [];
                for (var stat of reqList) {
                    var need = data.req[stat];
                    var current = finalStats[stat] || 0;
                    var ok = current >= need;
                    details.push(stat + '：' + current + (ok ? ' ✓' : ' ✗ (需≥' + need + ')'));
                    if (ok) anyMet = true;
                }
                html += '· 需满足以下任一条件：<br>';
                html += '  ' + details.join('；') + '<br>';
                meetsAll = anyMet;
            } else {
                for (var stat2 of reqList) {
                    var need2 = data.req[stat2];
                    var current2 = finalStats[stat2] || 0;
                    var ok2 = current2 >= need2;
                    html += '· ' + stat2 + ' ≥ ' + need2 + '：<span class="' + (ok2 ? 'jrpg-req-ok' : 'jrpg-req-fail') + '">当前 ' + current2 + (ok2 ? ' ✓' : ' ✗') + '</span><br>';
                    if (!ok2) meetsAll = false;
                }
            }

            if (data.extra) {
                html += '· 额外要求：' + data.extra + '<br>';
            }

            html += '<b style="color:' + (meetsAll ? '#27ae60' : '#e74c3c') + ';">' + (meetsAll ? '✓ 满足转职条件' : '✗ 未满足转职条件') + '</b>';
            reqText.innerHTML = html;
            reqBox.style.display = 'block';
            return meetsAll;
        }

        // ============================================================
        //  计算 HP / MP / SP
        // ============================================================
        function calcStats() {
            var extraCha = isTransmigrationLocked ? 3 : 0;

            ['str', 'dex', 'con', 'int', 'wis', 'cha'].forEach(function(k) {
                var base = baseAttrs[k] + raceBonus[k];
                if (k === 'cha') base += extraCha;
                document.getElementById('final-' + k).innerText = base;
            });

            var selMain = document.getElementById('cc-class');
            var selSub1 = document.getElementById('cc-subclass1');
            var selSub2 = document.getElementById('cc-subclass2');
            var totalLvl = parseInt(document.getElementById('cc-level').value) || 1;

            var conF = baseAttrs.con + raceBonus.con;
            var intF = baseAttrs.int + raceBonus.int;
            var wisF = baseAttrs.wis + raceBonus.wis;

            var calcHP = 0;
            var calcMP = 0;
            baseSP = 0;

            if (selMain.value === '无职业') {
                calcHP = 6 + conF + (totalLvl - 1) * (4 + conF);
                finalHP = calcHP;
                finalMP = 0;
                baseSP = 0;
                document.getElementById('calc-hp').innerText = finalHP;
                document.getElementById('calc-mp').innerText = '0';
                document.getElementById('disp-lvl').innerText = totalLvl;
                return;
            }

            if (selMain.selectedIndex <= 0) {
                finalHP = conF + 6 + ((totalLvl - 1) * 4);
                finalMP = 0;
                document.getElementById('calc-hp').innerText = finalHP;
                document.getElementById('calc-mp').innerText = finalMP;
                document.getElementById('disp-lvl').innerText = totalLvl;
                return;
            }

            var mainOpt = selMain.options[selMain.selectedIndex];
            var sub1Opt = selSub1.value ? selSub1.options[selSub1.selectedIndex] : null;
            var sub2Opt = selSub2.value ? selSub2.options[selSub2.selectedIndex] : null;

            var mainHpDice = parseInt(mainOpt.getAttribute('data-hp') || 8);
            calcHP += mainHpDice + conF;

            if (allocatedJobLevels.main > 1) {
                // 使用最大骰子值（满骰）而非平均值
                calcHP += (allocatedJobLevels.main - 1) * (mainHpDice + conF);
            }
            if (sub1Opt && allocatedJobLevels.sub1 > 0) {
                var s1HpDice = parseInt(sub1Opt.getAttribute('data-hp') || 8);
                calcHP += allocatedJobLevels.sub1 * (s1HpDice + conF);
            }
            if (sub2Opt && allocatedJobLevels.sub2 > 0) {
                var s2HpDice = parseInt(sub2Opt.getAttribute('data-hp') || 8);
                calcHP += allocatedJobLevels.sub2 * (s2HpDice + conF);
            }

            var allocatedSum = allocatedJobLevels.main + allocatedJobLevels.sub1 + allocatedJobLevels.sub2;
            var unalloc = totalLvl - allocatedSum;
            if (unalloc > 0) {
                calcHP += unalloc * (4 + conF);
            }

            function addMpForJob(opt, levels) {
                if (!opt || levels <= 0) return 0;
                var mpType = opt.getAttribute('data-mp');
                // 使用MP骰子（data-mpdice），若未设置则回退为4
                var mpBase = parseInt(opt.getAttribute('data-mpdice') || 4);
                if (mpType === 'int') return levels * (mpBase + (intF - 10 > 0 ? Math.floor((intF - 10) / 2) : 0));
                if (mpType === 'wis') return levels * (mpBase + (wisF - 10 > 0 ? Math.floor((wisF - 10) / 2) : 0));
                return 0;
            }
            calcMP += addMpForJob(mainOpt, allocatedJobLevels.main);
            calcMP += addMpForJob(sub1Opt, allocatedJobLevels.sub1);
            calcMP += addMpForJob(sub2Opt, allocatedJobLevels.sub2);

            // SP = 技能点（每级点数×等级）用于购买技能
            baseSP += (parseInt(mainOpt.getAttribute('data-sp') || 0) * allocatedJobLevels.main);
            if (sub1Opt) baseSP += (parseInt(sub1Opt.getAttribute('data-sp') || 0) * allocatedJobLevels.sub1);
            if (sub2Opt) baseSP += (parseInt(sub2Opt.getAttribute('data-sp') || 0) * allocatedJobLevels.sub2);

            finalHP = calcHP;
            finalMP = calcMP;

            document.getElementById('calc-hp').innerText = finalHP;
            document.getElementById('calc-mp').innerText = finalMP;
            document.getElementById('disp-lvl').innerText = totalLvl;
        }

      function updateClass() {
    var totalLvl = parseInt(document.getElementById('cc-level').value) || 1;
    if (allocatedJobLevels.main === 0 && totalLvl > 0) {
        allocatedJobLevels.main = totalLvl;
    }

    var selMain = document.getElementById('cc-class');
    var selSub1 = document.getElementById('cc-subclass1');
    var selSub2 = document.getElementById('cc-subclass2');
    var allocBox = document.getElementById('job-allocator-box');
    var tree = document.getElementById('skill-tree');

    if (!tree) {
        console.error('❌ 未找到 id="skill-tree" 的元素');
        return;
    }

    // 职业要求检查
    if (selMain.value && selMain.value !== "无职业") {
        checkJobRequirements(selMain.value);
    } else {
        document.getElementById('job-requirements-display').style.display = 'none';
    }

    if (!selMain.value || selMain.value === '') {
        allocBox.style.display = 'none';
        tree.innerHTML = '<div style="text-align:center; color:#aaa; margin-top:10px;">请先选择职业</div>';
        calcStats();
        updateSpDisplay();
        return;
    }

    // 分配器显示
    allocBox.style.display = 'block';
    document.getElementById('alloc-total-lvl').innerText = totalLvl;
    var allocatedSum = allocatedJobLevels.main + allocatedJobLevels.sub1 + allocatedJobLevels.sub2;
    document.getElementById('alloc-remain-lvl').innerText = totalLvl - allocatedSum;

    var allocHtml = '';
    allocHtml += '<div class="jrpg-lvl-row"><span>' + selMain.value +
        ' (主修)</span><div class="jrpg-lvl-controls"><button class="jrpg-btn-sm" onclick="changeAlloc(\'main\', -1)">−</button><span class="jrpg-lvl-val">' +
        allocatedJobLevels.main + '</span><button class="jrpg-btn-sm" onclick="changeAlloc(\'main\', 1)">+</button></div></div>';
    if (selSub1.value) {
        allocHtml += '<div class="jrpg-lvl-row"><span>' + selSub1.value +
            ' (兼职1)</span><div class="jrpg-lvl-controls"><button class="jrpg-btn-sm" onclick="changeAlloc(\'sub1\', -1)">−</button><span class="jrpg-lvl-val">' +
            allocatedJobLevels.sub1 + '</span><button class="jrpg-btn-sm" onclick="changeAlloc(\'sub1\', 1)">+</button></div></div>';
    }
    if (selSub2.value) {
        allocHtml += '<div class="jrpg-lvl-row"><span>' + selSub2.value +
            ' (兼职2)</span><div class="jrpg-lvl-controls"><button class="jrpg-btn-sm" onclick="changeAlloc(\'sub2\', -1)">−</button><span class="jrpg-lvl-val">' +
            allocatedJobLevels.sub2 + '</span><button class="jrpg-btn-sm" onclick="changeAlloc(\'sub2\', 1)">+</button></div></div>';
    }
    document.getElementById('alloc-rows').innerHTML = allocHtml;

    calcStats();

    // ----- 构建技能树（保留旧勾选状态） -----
    var oldSelected = selectedSkills.slice(); // 保存旧状态
    selectedSkills = []; // 重置，后续根据旧状态重新填充
    var treeHtml = '';

    var activeJobs = [];
    if (selMain.value && selMain.value !== "无职业") {
        activeJobs.push({ name: selMain.value, isMain: true, allocLvl: allocatedJobLevels.main });
    }
    if (selSub1.value) {
        activeJobs.push({ name: selSub1.value, isMain: false, allocLvl: allocatedJobLevels.sub1 });
    }
    if (selSub2.value) {
        activeJobs.push({ name: selSub2.value, isMain: false, allocLvl: allocatedJobLevels.sub2 });
    }

    // 确保 DLC 技能已加载
    if (typeof meimeiSkillData !== 'undefined') {
        for (var job in meimeiSkillData) {
            if (!dbSkills[job]) dbSkills[job] = meimeiSkillData[job];
        }
    }
    if (typeof dayanSkillData !== 'undefined') {
        for (var job in dayanSkillData) {
            if (!dbSkills[job]) dbSkills[job] = dayanSkillData[job];
        }
    }

    activeJobs.forEach(function(job) {
        var skillList = dbSkills[job.name];
        if (!skillList || skillList.length === 0) {
            if (meimeiSkillData && meimeiSkillData[job.name]) {
                skillList = meimeiSkillData[job.name];
                dbSkills[job.name] = skillList;
            } else if (dayanSkillData && dayanSkillData[job.name]) {
                skillList = dayanSkillData[job.name];
                dbSkills[job.name] = skillList;
            }
        }

        if (skillList && skillList.length > 0) {
            treeHtml += '<div style="font-weight:bold; color:#8b6b4a; margin: 8px 0 4px 0; border-bottom:1px solid #d2b48c;">◆ ' +
                job.name + (job.isMain ? ' (主修)' : ' (兼职)') + ' - 分配: ' + job.allocLvl + ' 级</div>';
            skillList.forEach(function(sk) {
                var locked = job.allocLvl < sk.lvl;
                var skillValue = '[' + job.name + '] ' + sk.n;
                var isChecked = oldSelected.indexOf(skillValue) !== -1;
                // 如果之前勾选过且现在未锁定，则重新加入 selectedSkills
                if (isChecked && !locked) {
                    selectedSkills.push(skillValue);
                }
                treeHtml += '<div class="jrpg-skill-item" style="' + (locked ? 'opacity:0.4;' : '') +
                    '"><input type="checkbox" value="' + skillValue + '" data-c="' + sk.c +
                    '" onchange="toggleSkill(this)" ' + (locked ? 'disabled' : '') + (isChecked && !locked ? ' checked' : '') +
                    '><div style="flex:1;"><div style="font-weight:bold;color:#6b2e2e;">' + sk.n +
                    ' <span style="color:#c0392b;font-size:11px;">(-' + sk.c + 'SP)</span>' + (locked ?
                        '<span style="color:#e74c3c;font-size:11px;"> [需该职业Lv' + sk.lvl + ']</span>' :
                        '') +
                    '</div><div class="jrpg-skill-desc">' + sk.d + '</div></div></div>';
            });
        } else {
            treeHtml += '<div style="font-weight:bold; color:#8b6b4a; margin: 8px 0 4px 0; border-bottom:1px solid #d2b48c;">◆ ' +
                job.name + (job.isMain ? ' (主修)' : ' (兼职)') + '</div>';
            treeHtml += '<div style="color:#e67e22; font-style:italic;">该职业暂无技能数据，可自行添加。</div>';
        }
    });

    if (treeHtml === '') {
        treeHtml = '<div style="text-align:center; color:#aaa; margin-top:10px;">没有可用的技能</div>';
    }

    tree.innerHTML = treeHtml;
    tree.style.display = 'block';
    tree.style.visibility = 'visible';
    tree.style.opacity = '1';
    tree.style.height = 'auto';

    updateSpDisplay();
}


        // ============================================================
        //  加护详情 & 龙裔限制
        // ============================================================
        function updateBlessingDetail() {
            var sel = document.getElementById('cc-blessing-type');
            var opt = sel.options[sel.selectedIndex];
            var desc = opt.getAttribute('data-desc') || '';
            document.getElementById('blessing-detail').innerText = desc;
            checkDragonBlessing();
        }

        function checkDragonBlessing() {
            var race = document.getElementById('cc-race').value;
            var bless = document.getElementById('cc-blessing-type');
            if (bless.value === "神龙命格" && race !== "龙裔") {
                alert("【世界法则】神龙命格仅限龙裔种族。已重置。");
                bless.value = "无";
                updateBlessingDetail();
            }
        }

        function checkFaithAndRace() {
            var race = document.getElementById('cc-race').value;
            var faithSel = document.getElementById('cc-faith');
            var faithVal = faithSel.value;
            var totemGods = ['巨狼灵·加尔姆', '铁角灵·巴尔古夫', '巨熊灵·乌尔萨', '裂风灵·瑟尔温', '暗鳞灵·希索拉', '泥牙灵·格罗什'];
            if (totemGods.indexOf(faithVal) !== -1 && race !== "兽人") {
                alert("【世界法则】图腾诸神仅限兽人种族信仰。已重置为无信仰。");
                faithSel.value = "无信仰";
            }
        }

        // ============================================================
        //  时期详情
        // ============================================================
        function updateEraDetail() {
            var sel = document.getElementById('cc-era');
            var opt = sel.options[sel.selectedIndex];
            var desc = opt.getAttribute('data-desc') || '';
            document.getElementById('era-detail').innerText = desc;
            var dispEra = document.getElementById('disp-era');
            if (dispEra) dispEra.innerText = sel.value;
        }

        // ============================================================
        //  商店 / 背包
        // ============================================================
        function updateInventoryDisplay() {
            var disp = document.getElementById('disp-inventory');
            var items = [];
            for (var k in inventory) items.push(k + '×' + inventory[k]);
            disp.innerText = items.length > 0 ? items.join("、") : "空无一物";
        }

        function buyItem(name, price) {
            if (myMoney >= price) {
                myMoney -= price;
                updateMoneyDisplay();
                inventory[name] = (inventory[name] || 0) + 1;
                updateInventoryDisplay();
            } else {
                alert('资金不足！需要' + price + '银盾，当前' + myMoney + '银盾。');
            }
        }

        function buyKit(type) {
            var kits = {
                warrior: { items: { '铁制武器': 1, '木质圆盾': 1, '冒险者行囊': 1 }, cost: 8 },
                ranger: { items: { '短弓与箭囊': 1, '冒险者行囊': 1, '初级治疗药剂': 2 }, cost: 10 },
                mage: { items: { '初级法杖': 1, '学徒法袍': 1, '基础术式教本': 1 }, cost: 23 },
                priest: { items: { '神明圣徽': 1, '学徒法袍': 1, '初级治疗药剂': 3 }, cost: 13 },
                scout: { items: { '铁制武器': 1, '斥候工具组': 1, '冒险者行囊': 1 }, cost: 12 },
                heavy: { items: { '铁制武器': 1, '制式锁子甲': 1, '初级治疗药剂': 2 }, cost: 34 }
            };
            var kit = kits[type];
            if (myMoney >= kit.cost) {
                myMoney -= kit.cost;
                updateMoneyDisplay();
                for (var k in kit.items) inventory[k] = (inventory[k] || 0) + kit.items[k];
                updateInventoryDisplay();
            } else {
                alert('资金不足！此装备包需要' + kit.cost + '银盾，当前' + myMoney + '银盾。');
            }
        }

        function clearInventory() {
            var lvl = parseInt(document.getElementById('cc-level').value) || 1;
            myMoney = 10 + (lvl - 1) * 5;
            inventory = {};
            updateMoneyDisplay();
            updateInventoryDisplay();
        }

        // ============================================================
        //  提交角色 (新增：包含伙伴详细数值)
        // ============================================================
        function submitCC() {
            var charName = document.getElementById('cc-name').value || "无名者";
            var gender = document.getElementById('cc-gender').value;
            var age = document.getElementById('cc-age').value || "不明";
            var identity = document.getElementById('cc-identity').value || "未知的异界来客";
            var race = document.getElementById('cc-race').value || "未知种族";
            var loc = document.getElementById('cc-location').value || "某处未知";

            var mainJob = document.getElementById('cc-class').value;
            var subJob1 = document.getElementById('cc-subclass1').value;
            var subJob2 = document.getElementById('cc-subclass2').value;

            var jobStr = "无职业";
            if (mainJob && mainJob !== "无职业") {
                jobStr = mainJob + "(Lv." + allocatedJobLevels.main + ")";
                var subs = [];
                if (subJob1) subs.push(subJob1 + "(Lv." + allocatedJobLevels.sub1 + ")");
                if (subJob2 && subJob2 !== subJob1) subs.push(subJob2 + "(Lv." + allocatedJobLevels.sub2 + ")");
                if (subs.length > 0) jobStr += " / 兼职: " + subs.join(', ');
            } else if (mainJob === "无职业") {
                jobStr = "无职业 (Lv." + (parseInt(document.getElementById('cc-level').value) || 1) + ")";
            }

            var lvl = parseInt(document.getElementById('cc-level').value) || 1;
            var faith = document.getElementById('cc-faith').value || "无信仰";

            var eraSel = document.getElementById('cc-era');
            var era = eraSel.value || "暗流期";
            var eraTension = eraSel.options[eraSel.selectedIndex].getAttribute('data-tension') || "35";

            var blessType = document.getElementById('cc-blessing-type').value;
            var blessDesc = document.getElementById('blessing-detail').innerText;
            if (blessType === "无") blessType = "";
            var customBless = document.getElementById('cc-custom-trait').value;
            var trait = [blessType, customBless].filter(Boolean).join("；") || "无加护";
            var traitDetail = blessType ? blessDesc : "无";

          // ----- 构建完整的技能列表（直接从 DOM 读取勾选的技能）-----
var skillsToOutput = [];
document.querySelectorAll('.jrpg-skill-item input[type="checkbox"]:checked').forEach(function(cb) {
    skillsToOutput.push(cb.value);
});

// 添加自定义技能
var customSkills = document.getElementById('cc-custom-skills').value;
if (customSkills) {
    customSkills.split(/[,，、\s]+/).forEach(function(s) {
        s = s.trim();
        if (s) skillsToOutput.push(s);
    });
}

// 处理技能描述
var allSkillsWithDesc = skillsToOutput.map(function(sk) {
    var match = sk.match(/^\[(.+?)\]\s*(.+)$/);
    if (match) {
        var jobName = match[1];
        var skillName = match[2];
        if (dbSkills[jobName]) {
            var found = dbSkills[jobName].find(function(item) { return item.n === skillName; });
            if (found && found.d) {
                return skillName + "：" + found.d;
            }
        }
        return skillName;
    }
    return sk;
});
var skillStr = allSkillsWithDesc.length > 0 ? allSkillsWithDesc.join("\n") : "无";

            // ----- 伙伴信息（包含详细数值）-----
            var npcCards = document.querySelectorAll('.jrpg-npc-card');
            var selectedCompanions = [];
            npcCards.forEach(function(card) {
                var checkbox = card.querySelector('.npc-checkbox');
                if (checkbox && checkbox.checked) {
                    var npcId = checkbox.getAttribute('data-npc-id');
                    var detailData = npcDetails[npcId];
                    var editZone = card.querySelector('.jrpg-npc-edit-zone');
                    var npcName = editZone.querySelector('.npc-edit-name').value || '未知';
                    var npcRace = editZone.querySelector('.npc-edit-race').value || '未知种族';
                    var npcClass = editZone.querySelector('.npc-edit-class').value || '无职业';
                    var npcDesc = editZone.querySelector('.npc-edit-desc').value || '无描述';

                    var npcInfo = '[' + npcName + '] (' + npcRace + ' / ' + npcClass + ')\n   背景：' + npcDesc;
                    // 如果有详细数据，附加数值
                    if (detailData) {
                        npcInfo += '\n   【详细数值】';
                        npcInfo += '\n   HP:' + detailData.hp + ' 防御:' + detailData.defense + ' 速度:' + detailData.speed + ' 先攻:' + detailData.init;
                        npcInfo += '\n   属性：';
                        var attrParts = [];
                        for (var k in detailData.attrs) attrParts.push(k + ':' + detailData.attrs[k]);
                        npcInfo += attrParts.join(' ');
                        npcInfo += '\n   攻击：' + detailData.attack;
                        if (detailData.abilities && detailData.abilities.length) {
                            npcInfo += '\n   能力：' + detailData.abilities.join('；');
                        }
                        npcInfo += '\n   态度：' + detailData.attitude + ' 好感：' + detailData.favor + ' 状态：' + detailData.status;
                    }
                    selectedCompanions.push(npcInfo);
                }
            });

            // 自定义伙伴（无详细数据）
            var compName = document.getElementById('cc-comp-name').value;
            var compRace = document.getElementById('cc-comp-race').value;
            var compClass = document.getElementById('cc-comp-class').value;
            var compRelation = document.getElementById('cc-comp-relation').value || '';
            var compDesc = document.getElementById('cc-comp-desc').value;

            if (compName || compDesc) {
                var customCompStr = '[' + (compName || '无名伙伴') + '] (' + (compRace || '未知种族') + ' / ' + (compClass || '未知职业') + ')';
                if (compRelation) customCompStr += '\n   与主角关系：' + compRelation;
                if (compDesc) customCompStr += '\n   背景：' + compDesc;
                selectedCompanions.push(customCompStr);
            }

            var companionStr = selectedCompanions.length > 0 ? selectedCompanions.join('\n\n') : '独自一人';
            var spiritStr = selectedSpirit ? (spiritNames[selectedSpirit] || selectedSpirit) : '无';

            // ----- 属性汇总 -----
            var extraCha = isTransmigrationLocked ? 3 : 0;
            var fStr = baseAttrs.str + raceBonus.str;
            var fDex = baseAttrs.dex + raceBonus.dex;
            var fCon = baseAttrs.con + raceBonus.con;
            var fInt = baseAttrs.int + raceBonus.int;
            var fWis = baseAttrs.wis + raceBonus.wis;
            var fCha = baseAttrs.cha + raceBonus.cha + extraCha;

            var copperMoney = myMoney * 10;
            var invArr = [];
            for (var k in inventory) invArr.push(k + "×" + inventory[k]);
            var invStr = invArr.length > 0 ? invArr.join("、") : "空无一物";

            var includeQuest = document.getElementById('include-quest').checked;
            var currentQuest = "";
            if (includeQuest) {
                currentQuest = "当前主线·序章: 异界者的第一滴血与职业试炼\n" +
                    "背景: 本源意志将你强行投放在阿尔比恩王国边境的某个偏远镇子的后巷。你手无寸铁，没有任何职业基础，连通用语都说得磕磕绊绊。\n" +
                    "目标: 尽快找到门路，获取一份能立足的力量体系。\n" +
                    "奖励: 解锁第一个基础职业，获得生锈武器，少量铜盾与生存物资，开启王国主线。";
            }

            // ----- 构建完整消息 -----
            var msgText =
                "[系统指令：玩家已完成角色创建。" + (includeQuest ? "当前主线为序章。" : "") + "请作为GM，根据以下设定生成一段开场白（包含主角降临" + loc +
                "的场景氛围与所见所闻），并在回复末尾严格输出<UpdateVariable> JSON Patch指令初始化所有变量。注意，若是婴儿开局，请描绘初生时的感知。]\n\n【角色信息】\n姓名：" +
                charName + "\n性别：" + gender + "\n年龄：" + age + "\n种族：" + race + "\n身份背景：" + identity +
                "\n\n【战斗数据】\n总等级：Lv." + lvl + "\n职业分布：" + jobStr + "\n信仰：" + faith + "\n力量:" + fStr +
                " / 敏捷:" + fDex + " / 体质:" + fCon + " / 智力:" + fInt + " / 感知:" + fWis + " / 魅力:" + fCha +
                "\n最大HP：" + finalHP + "\n最大MP：" + finalMP + "\n已学技能：\n" + skillStr +
                "\n\n【本源加护】\n" + trait + "\n" + (traitDetail !== "无" ? "加护效果：" + traitDetail : "") +
                "\n\n【初始状态】\n世界时期：" + era + " (紧张度" + eraTension + "/100)\n降临地点：" + loc + "\n同行伙伴：\n" +
                companionStr + "\n指引英灵：" + spiritStr + "\n剩余资金：" + copperMoney + "铜盾\n携带物品：" + invStr;

            if (includeQuest && currentQuest) {
                msgText += "\n\n【当前主线】\n" + currentQuest;
            }

            document.getElementById('jrpg-result-text').value = msgText;
            document.getElementById('jrpg-result-box').style.display = 'block';
            document.getElementById('jrpg-result-box').scrollIntoView({ behavior: 'smooth' });

            console.log('生成的角色消息总长度：' + msgText.length + ' 字符');
            console.log('技能数量：' + allSkillsWithDesc.length);

            if (msgText.length > 4000) {
                var copyBtn = document.querySelector('.jrpg-copy-btn');
                if (copyBtn) {
                    copyBtn.style.background = '#e67e22';
                    copyBtn.textContent = '⚠️ 消息过长，请点击此处复制后手动发送';
                }
                alert('⚠️ 角色数据较长（超过4000字符），建议点击“一键复制”按钮后手动粘贴发送，避免被截断。');
            } else {
                alert('✅ 角色数据已生成！请点击“一键复制”按钮，然后粘贴到聊天输入框发送。');
            }
        }

        // ============================================================
        //  复制结果 + 自动填入聊天输入框
        // ============================================================
        function copyResult() {
            var text = document.getElementById('jrpg-result-text').value;
            if (!text) {
                alert('没有可复制的内容，请先生成角色数据。');
                return;
            }

            var afterCopy = function() {
                try {
                    var ta = document.getElementById('send_textarea');
                    if (ta) {
                        ta.value = text;
                        ta.dispatchEvent(new Event('input', { bubbles: true }));
                        ta.focus();
                        ta.scrollIntoView({ behavior: 'smooth', block: 'center' });
                        alert('✅ 已复制到剪贴板，并已填入聊天输入框！\n\n请检查内容后点击发送。');
                    } else {
                        alert('✅ 已复制到剪贴板！\n\n请粘贴到聊天输入框并发送。');
                    }
                } catch (e) {
                    alert('✅ 已复制到剪贴板！\n\n请粘贴到聊天输入框并发送。');
                }
            };

            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(text).then(afterCopy).catch(function() {
                    fallbackCopy(text, afterCopy);
                });
            } else {
                fallbackCopy(text, afterCopy);
            }
        }

        function fallbackCopy(text, callback) {
            var ta = document.getElementById('jrpg-result-text');
            ta.select();
            ta.setSelectionRange(0, 99999);
            try {
                document.execCommand('copy');
                callback();
            } catch (e) {
                alert('复制失败，请手动选中文本框内容并复制（Ctrl+C）。');
            }
        }

        // ============================================================
        //  初始化
        // ============================================================
        updateMoneyDisplay();
        document.getElementById('cc-max-points').innerText = getMaxPoints(1);
        updateEraDetail();
        toggleMainQuestEntry(document.getElementById('include-quest').checked);
        console.log('✅ 转生契约已加载 (v1.5 新增伙伴详细数值)');

        // ============================================================
        //  🐑 咩咩大陆 DLC 逻辑（保留原样）
        // ============================================================
        var meimeiDlcEnabled = false;
        var meimeiLocationOptions = [
            { value: '咩咩大陆·白云头冠王国-云顶高地', text: '云顶高地 (白云头冠王国)' },
            { value: '咩咩大陆·软草甸王国-低地平原', text: '低地平原 (软草甸王国)' },
            { value: '咩咩大陆·自由青草城邦-南部三角洲', text: '南部三角洲 (自由青草城邦)' },
            { value: '咩咩大陆·魔王领-黑色荆棘堡', text: '黑色荆棘堡 (魔王领)' }
        ];
        var meimeiClassOptions = [
            { value: '连撞卫士', text: '连撞卫士 (碰撞先锋)', dataHp: '6', dataSp: '6', dataMp: '0' },
            { value: '绒毛骑士', text: '绒毛骑士 (防御厚重)', dataHp: '8', dataSp: '6', dataMp: '0' },
            { value: '寻草射手', text: '寻草射手 (远程牵制)', dataHp: '5', dataSp: '0', dataMp: 'wis' },
            { value: '咩语神官', text: '咩语神官 (辅助治愈)', dataHp: '4', dataSp: '0', dataMp: 'wis' }
        ];
        var meimeiPresetOption = {
            value: '你是一名来自卡兰蒂亚城邦的水手，在一次航行中被卷入风暴，醒来时发现自己漂流到了咩咩大陆的海岸。这里的一切与你所知的世界截然不同。',
            text: '🐑 穿越风暴抵达咩咩大陆的城邦水手'
        };
        var dlcEntriesContent = {
            '[DLC]咩咩大陆': '',
            '[DLC]咩咩大陆/国家': '',
            '[DLC]咩咩大陆/职业技能树': '',
            '[DLC]咩咩大陆/地区': '',
            '[DLC]咩咩大陆/历史脉络': '',
            '[DLC]咩咩大陆/乌云魔王': '',
            '[DLC]咩咩大陆/咩咩羊': '',
            '[DLC]咩咩大陆/主要NPC': ''
        };
        var meimeiSkillData = {
            '连撞卫士': [
                { lvl: 1, n: '蓄力头槌', c: 2, d: '[主动]SP消耗2。后退两步后猛烈撞击目标，命中后使得目标敏捷豁免劣势，并强制将其平移15尺。' },
                { lvl: 1, n: '蹄部践踏', c: 1, d: '[主动]SP消耗1。用力踩踏草地，让周围10尺内敌人的移动速度本轮减半。' },
                { lvl: 3, n: '泥巴翻滚', c: 2, d: '[被动]在泥土或草地上战斗时，所有受到的钝击伤害自动减免2点（最低为1）。' },
                { lvl: 5, n: '无畏冲锋', c: 3, d: '[主动]SP消耗3。向前方直线发起20尺冲刺，路径上体型不大于自身的敌人力量豁免DC14失败则被撞开5尺并倒地。' },
                { lvl: 7, n: '铁头功', c: 2, d: '[被动]所有头槌类技能命中时，若伤害掷骰最大值，目标额外陷入1轮眩晕（无法执行标准动作）。' }
            ],
            '绒毛骑士': [
                { lvl: 1, n: '毛团庇护', c: 3, d: '[主动]SP消耗3。膨胀羊毛，为自身及紧贴的一名友方吸收接下来3次物理冲撞，反弹近身推搡的敌人。' },
                { lvl: 1, n: '高傲咩叫', c: 0, d: '[主动]消耗行动。进行魅力检定，成功则迫使周围等阶低于自己的普通羊低头让路。' },
                { lvl: 3, n: '棉花糖吸收', c: 2, d: '[被动]每次受到超过5点的单次物理伤害时，自动恢复1点SP。' },
                { lvl: 5, n: '绝对体积', c: 2, d: '[被动]刻意抖毛增大体积，身后友方获得半掩护（防御值+2）。' },
                { lvl: 7, n: '翻滚碾压', c: 4, d: '[主动]SP消耗4。缩成毛球滚动15尺，沿途敌人敏捷豁免DC14失败则被碾压，剥夺下一轮移动动作。' }
            ],
            '寻草射手': [
                { lvl: 1, n: '黏糊糊草籽', c: 1, d: '[主动]消耗1动作。射出沾满植物黏液的特化草籽，命中后不造成伤害，但目标敏捷永久-2，持续三轮。' },
                { lvl: 1, n: '花粉爆弹', c: 2, d: '[主动]MP消耗2。射出压缩花粉，落点周围15尺所有生物体质豁免DC12失败则打喷嚏，失去下一轮标准动作。' },
                { lvl: 3, n: '灵敏嗅觉', c: 2, d: '[被动]对甜味和草香极度敏感，追踪或察觉隐藏敌人/陷阱时感知(察觉)检定优势。' },
                { lvl: 5, n: '荆棘缠绕箭', c: 3, d: '[主动]MP消耗3。射出魔力藤蔓箭矢，命中后目标移动速度归零持续2轮，需力量豁免DC14挣脱。' },
                { lvl: 7, n: '跳跃射击', c: 2, d: '[被动]使用远程射击后，可立刻作为自由动作进行5尺平移，不触发借机攻击。' }
            ],
            '咩语神官': [
                { lvl: 1, n: '甘霖与软化', c: 3, d: '[主动]MP消耗3。将15尺内一处地形或障碍物变为海绵般弹性材质，持续10分钟，防止同伴撞伤。' },
                { lvl: 1, n: '理毛抚慰', c: 1, d: '[主动]消耗1动作。抚摸目标，清除其所有污垢与减益心理状态，恢复2d6+感知修正的HP，并附带助眠效果。' },
                { lvl: 3, n: '暖阳微光', c: 2, d: '[被动]散发温暖气息，紧贴自身的友方角色每轮结束时自动恢复2点HP。' },
                { lvl: 5, n: '毛发蓬松术', c: 3, d: '[主动]MP消耗3。使一名友方毛发/衣物极度膨胀，获得10点临时HP，并免疫下一次强制击退效果。' },
                { lvl: 7, n: '安抚之声', c: 4, d: '[主动]MP消耗4。发出柔和的咩叫，半径20尺内所有友方解除恐惧、狂躁及眩晕状态。' }
            ]
        };
        var meimeiRaceOption = {
            value: '咩咩羊',
            text: '咩咩羊 (体+2 感+1)',
            dataBonus: '{"con":2,"wis":1}'
        };

        async function toggleMeimeiDLC(enable) {
            meimeiDlcEnabled = enable;
            try {
                const wbName = '伊瑟利亚';
                for (const entryName of Object.keys(dlcEntriesContent)) {
                    await ensureMeimeiEntry(wbName, entryName, enable);
                }
                console.log('✅ 咩咩大陆 DLC 世界书条目已' + (enable ? '启用' : '禁用'));
            } catch (e) {
                console.error('⚠ 同步咩咩大陆世界书条目失败:', e);
            }
            toggleMeimeiLocationOptions(enable);
            toggleMeimeiClassOptions(enable);
            toggleMeimeiPresetOption(enable);
            toggleMeimeiDesc(enable);
            toggleMeimeiRaceOption(enable);
            toggleMeimeiSkillData(enable);
            updateClass();
        }

        async function ensureMeimeiEntry(wbName, entryName, enable) {
            try {
                const entries = await getWorldbook(wbName);
                let target = entries.find(e => e.name === entryName);
                if (!target) {
                    await createWorldbookEntries(wbName, [{
                        name: entryName,
                        enabled: enable,
                        content: dlcEntriesContent[entryName] || '',
                        strategy: { type: 'constant', keys: [], keys_secondary: { logic: 'and_any', keys: [] }, scan_depth: 'same_as_global' },
                        position: { type: 'before_character_definition', role: 'system', depth: 0, order: 0 },
                        probability: 100,
                        recursion: { prevent_incoming: false, prevent_outgoing: false, delay_until: null },
                        effect: { sticky: null, cooldown: null, delay: null }
                    }]);
                } else {
                    target.enabled = enable;
                    await replaceWorldbook(wbName, entries.map(e => e.name === entryName ? target : e));
                }
            } catch (e) {
                console.error(`确保咩咩大陆条目 ${entryName} 失败:`, e);
                throw e;
            }
        }

        function toggleMeimeiLocationOptions(show) {
            var locSel = document.getElementById('cc-location');
            var existingGroup = document.querySelector('#cc-location optgroup[label="咩咩大陆"]');
            if (show) {
                if (!existingGroup) {
                    var optgroup = document.createElement('optgroup');
                    optgroup.label = '咩咩大陆';
                    meimeiLocationOptions.forEach(function(opt) {
                        var option = document.createElement('option');
                        option.value = opt.value;
                        option.textContent = opt.text;
                        optgroup.appendChild(option);
                    });
                    locSel.appendChild(optgroup);
                }
            } else {
                if (existingGroup) {
                    existingGroup.remove();
                    if (locSel.value && locSel.value.startsWith('咩咩大陆')) {
                        locSel.value = '';
                    }
                }
            }
        }

        function toggleMeimeiSkillData(enable) {
            if (enable) {
                for (var job in meimeiSkillData) {
                    if (!dbSkills[job]) {
                        dbSkills[job] = meimeiSkillData[job];
                    }
                }
            } else {
                for (var job in meimeiSkillData) {
                    delete dbSkills[job];
                }
            }
            if (!enable) {
                var classSel = document.getElementById('cc-class');
                if (classSel.value && meimeiSkillData.hasOwnProperty(classSel.value)) {
                    classSel.value = '';
                    updateClass();
                }
            }
        }

        function toggleMeimeiClassOptions(show) {
            var classSel = document.getElementById('cc-class');
            var existingGroup = document.querySelector('#cc-class optgroup[label="咩咩大陆"]');
            if (show) {
                if (!existingGroup) {
                    var optgroup = document.createElement('optgroup');
                    optgroup.label = '咩咩大陆';
                    meimeiClassOptions.forEach(function(opt) {
                        var option = document.createElement('option');
                        option.value = opt.value;
                        option.textContent = opt.text;
                        option.setAttribute('data-hp', opt.dataHp);
                        option.setAttribute('data-sp', opt.dataSp);
                        option.setAttribute('data-mp', opt.dataMp);
                        optgroup.appendChild(option);
                    });
                    classSel.appendChild(optgroup);
                }
            } else {
                if (existingGroup) {
                    existingGroup.remove();
                    if (classSel.value && meimeiClassOptions.some(o => o.value === classSel.value)) {
                        classSel.value = '';
                        updateClass();
                    }
                }
            }
        }

        function toggleMeimeiPresetOption(show) {
            var presetSel = document.getElementById('cc-identity-preset');
            var existingOption = document.querySelector('#cc-identity-preset option[value="' + meimeiPresetOption.value + '"]');
            if (show) {
                if (!existingOption) {
                    var option = document.createElement('option');
                    option.value = meimeiPresetOption.value;
                    option.textContent = meimeiPresetOption.text;
                    presetSel.appendChild(option);
                }
            } else {
                if (existingOption) {
                    existingOption.remove();
                }
            }
        }

        function toggleMeimeiRaceOption(show) {
            var raceSel = document.getElementById('cc-race');
            var existingOption = raceSel.querySelector('option[value="' + meimeiRaceOption.value + '"]');
            if (show) {
                if (!existingOption) {
                    var option = document.createElement('option');
                    option.value = meimeiRaceOption.value;
                    option.textContent = meimeiRaceOption.text;
                    option.setAttribute('data-bonus', meimeiRaceOption.dataBonus);
                    raceSel.appendChild(option);
                }
            } else {
                if (existingOption) {
                    existingOption.remove();
                    if (raceSel.value === meimeiRaceOption.value) {
                        raceSel.value = '';
                        updateRaceBonus();
                    }
                }
            }
        }

        function toggleMeimeiDesc(show) {
            var descDiv = document.getElementById('meimei-dlc-desc');
            if (show) {
                descDiv.style.display = 'block';
                descDiv.innerHTML = `
                    <b>🐑 咩咩大陆背景概述</b><br><br>
                    <b>位置：</b>伊瑟利亚世界极东海域，被迷雾云海隔绝。<br>
                    <b>法则：</b>童话法则——惰性魔力、伤害降级、环境软化，不存在致命伤害。<br>
                    <b>种族：</b>咩咩羊（唯一智慧种族），毛发蓬松，社会地位由毛量决定。<br>
                    <b>三大阵营：</b>白云头冠王国（东部高地）、软草甸王国（西部平原）、自由青草城邦（南部三角洲）。<br>
                    <b>特色：</b>无血战争（头角冲撞）、棉花糖权力、黄金剪刀之刑。<br>
                    <b>威胁：</b>乌云魔王·巴鲁巴（恶作剧与抢夺棉花糖）。<br>
                    <br>详细设定已同步至世界书条目，可在酒馆世界书中查看。
                `;
            } else {
                descDiv.style.display = 'none';
            }
        }

        // ============================================================
        //  🔥 大炎龙朝 DLC 逻辑（保留原样）
        // ============================================================
        var dayanDlcEnabled = false;
        var dayanLocationOptions = [
            { value: '大炎龙朝·长炎城', text: '帝都·长炎城 (皇城/炎祖心炉/龙脉七塔)' },
            { value: '大炎龙朝·凉州铁关', text: '凉州·铁关 (西境唯一隘口/三道铁闸/符文弩炮)' },
            { value: '大炎龙朝·南岭州', text: '南岭州 (极南瘴气/先民传送门遗迹/流配之地)' },
            { value: '大炎龙朝·青州', text: '青州 (东部沿海/渔盐海珍/小规模造船)' },
            { value: '大炎龙朝·荆州', text: '荆州 (南部富庶/丝绸稻米/脉宗势力)' },
            { value: '大炎龙朝·兖州', text: '兖州 (中南/铁矿煤炭/锻造业中心/龙骨工坊)' },
            { value: '大炎龙朝·幽州', text: '幽州 (北境苦寒/皮毛人参/悍勇府兵)' }
        ];
        var dayanRaceOption = {
            value: '炎脉龙裔',
            text: '炎脉龙裔 (体质+2 智力+1)',
            dataBonus: '{"con":2,"int":1}'
        };
        var dayanClassOptions = [
            { value: '炎术士', text: '炎术士 (火焰魔法专精/范围输出)', dataHp: '6', dataSp: '5', dataMp: 'int' },
            { value: '炎祖祭司', text: '炎祖祭司 (炎祖神术/治愈祝福)', dataHp: '8', dataSp: '4', dataMp: 'wis' },
            { value: '炎脉武士', text: '炎脉武士 (龙血近战/爆发续航)', dataHp: '10', dataSp: '4', dataMp: '0' },
            { value: '铁冠卫', text: '铁冠卫 (重装战阵/绝对防御)', dataHp: '12', dataSp: '3', dataMp: '0' }
        ];
        var dayanSkillData = {
            '炎术士': [
                { lvl: 1, n: '炎弹', c: 1, d: '[主动] MP2。远程魔法攻击，射程60尺，命中造成2d6火焰伤害' },
                { lvl: 1, n: '火焰操控', c: 1, d: '[主动] MP1。操控5尺范围内的现有火焰，可塑形、熄灭或转移' },
                { lvl: 1, n: '龙脉感应', c: 1, d: '[被动] 可感知30尺内其他龙脉节点持有者的存在与大致方位' },
                { lvl: 3, n: '灼烧射线', c: 2, d: '[主动] MP4。远程魔法攻击，射线120尺，命中造成3d8火焰伤害，目标燃烧（每轮1d4火焰，持续3轮）。前置：炎弹' },
                { lvl: 3, n: '炎盾', c: 2, d: '[主动·反应] MP3。受到攻击时激活，本次伤害-1d8，攻击者承受1d6火焰反伤。每日4次' },
                { lvl: 3, n: '炎祖低语', c: 2, d: '[被动] 施放火焰系魔法时，施法检定+1' },
                { lvl: 5, n: '火墙', c: 3, d: '[主动] MP6。召唤60尺长、10尺高的火焰墙，穿越者承受4d6火焰伤害，专注最长5轮。前置：火焰操控' },
                { lvl: 5, n: '炎爆术', c: 3, d: '[主动] MP7。指定点30尺内20尺范围爆炸，敏捷豁免DC16减半，造成5d6火焰伤害。前置：灼烧射线' },
                { lvl: 7, n: '熔岩涌流', c: 4, d: '[主动] MP10。指定60尺内15尺范围地面熔化，区域内敌人每轮承受3d8火焰伤害，移速减半，专注最长3轮。前置：火墙' },
                { lvl: 7, n: '龙脉燃魂', c: 4, d: '[主动·附赠动作] MP8+5HP。燃烧自身龙脉能量，下一个火焰系魔法伤害骰翻倍。每日2次' }
            ],
            '炎祖祭司': [
                { lvl: 1, n: '炎祖祝福', c: 1, d: '[主动] MP2。为一名友方目标祝福，下一次攻击或豁免检定+2，持续10分钟或至触发' },
                { lvl: 1, n: '净火', c: 1, d: '[主动] MP2。以神圣火焰净化一名目标，解除一项非诅咒类负面状态' },
                { lvl: 1, n: '炎祖之眼', c: 1, d: '[被动] 可感知30尺内任何对炎祖不敬的言行（谎言、亵渎等）' },
                { lvl: 3, n: '炎愈', c: 2, d: '[主动] MP4。以温热火焰治愈一名友方，恢复2d8+感知修正HP。前置：净火' },
                { lvl: 3, n: '神罚之焰', c: 2, d: '[主动] MP4。远程神术攻击，命中造成3d6神圣火焰伤害（对不死生物额外+1d6）' },
                { lvl: 3, n: '龙脉祝圣', c: 2, d: '[主动·仪式] MP6。为一名炎脉龙裔进行龙脉节点祝圣，该目标24小时内所有龙脉相关检定+2。每日1次' },
                { lvl: 5, n: '炎祖庇护', c: 3, d: '[主动] MP6。为30尺内所有友方提供炎祖庇护，火焰伤害免疫，专注最长3轮。前置：炎祖祝福' },
                { lvl: 5, n: '群体炎愈', c: 3, d: '[主动] MP8。治愈30尺内所有友方，每人恢复2d6+感知修正HP。前置：炎愈' },
                { lvl: 7, n: '炎祖审判', c: 4, d: '[主动] MP10。炎祖神火从天降临，感知豁免DC17，失败造成6d8神圣火焰伤害并燃烧3轮，成功减半且不燃烧。前置：神罚之焰' },
                { lvl: 7, n: '龙脉共鸣祈祷', c: 4, d: '[主动·仪式] MP8。向炎祖心炉发送祈祷，获得一条关于当前困境的模糊神谕。每周1次' }
            ],
            '炎脉武士': [
                { lvl: 1, n: '龙血锻体', c: 1, d: '[被动] HP上限+5，物理伤害减免+1（最低为1）' },
                { lvl: 1, n: '赤焰斩', c: 1, d: '[主动] SP1。近战攻击附带1d4火焰伤害，持续2轮' },
                { lvl: 3, n: '龙脉共鸣', c: 2, d: '[被动] 周围10尺内友方龙裔（含炎脉龙裔）攻击检定+1' },
                { lvl: 5, n: '炎龙息', c: 3, d: '[主动] SP3。喷吐15尺锥形火焰，造成2d6火伤，敏豁免DC14半伤' },
                { lvl: 7, n: '龙血觉醒', c: 4, d: '[主动] SP5。进入半龙化状态3轮，全属性+2，护甲+2' }
            ],
            '铁冠卫': [
                { lvl: 1, n: '铁壁防御', c: 1, d: '[被动] 持盾时防御额外+2' },
                { lvl: 1, n: '龙旗威慑', c: 1, d: '[主动] SP1。魅力检定优势，迫使低血者撤退' },
                { lvl: 1, n: '军阵熟练', c: 1, d: '[被动] 穿戴重甲时移动速度不降低，疲劳豁免+1' },
                { lvl: 1, n: '坚毅', c: 1, d: '[被动] 意志豁免+1' },
                { lvl: 3, n: '阵线坚守', c: 2, d: '[被动] 与至少一名友方相邻时，防御+1，意志豁免+1' },
                { lvl: 3, n: '盾墙推进', c: 2, d: '[主动] SP2。本轮移速减半，获得+3防御，相邻友方也获得+1防御' },
                { lvl: 3, n: '铁卫誓言', c: 2, d: '[主动] SP2。标记一名友方，自身承受其受到的下一次伤害的50%（伤害减免后）' },
                { lvl: 3, n: '战吼', c: 2, d: '[主动] SP2。周围20尺友方攻击+1，持续2轮' },
                { lvl: 5, n: '血契反击', c: 3, d: '[主动] SP3。受击后立即进行一次反击，伤害+2' },
                { lvl: 5, n: '龙卫战阵', c: 3, d: '[主动] SP3。20尺内所有友方获得防御+2，持续3轮' },
                { lvl: 5, n: '铁壁·进阶', c: 3, d: '[被动] 持盾时防御额外再+1（共+3），且盾击伤害提升为1d6' },
                { lvl: 5, n: '军阵治疗', c: 3, d: '[主动] SP3。自身恢复2d8HP，周围10尺友方恢复1d6HP' },
                { lvl: 7, n: '龙鳞护甲', c: 4, d: '[主动] SP3。自身获得10点临时HP，护甲+2，持续3轮' },
                { lvl: 7, n: '阵线固守', c: 4, d: '[被动] 未移动时，防御额外+2，无法被强制位移' },
                { lvl: 7, n: '战旗不倒', c: 4, d: '[主动] SP4。指定30尺内一点立下战旗，20尺内友方攻击+1，意志豁免+1，持续5轮' },
                { lvl: 7, n: '铁卫冲锋', c: 4, d: '[主动] SP3。冲锋后本次攻击+2，命中后目标力量豁免DC15否则被撞倒' }
            ]
        };
        var dayanDlcEntryNames = [
            '[DLC]大炎王朝',
            '[DLC]大炎王朝/地区详情',
            '[DLC]大炎王朝/历史脉络',
            '[DLC]大炎王朝/主要NPC',
            '[DLC]大炎王朝/动态剧情',
            '[DLC]大炎王朝/炎脉龙裔',
            '[DLC]大炎王朝/炎祖',
            '[DLC]大炎王朝/EJS职业控制器'
        ];

        async function toggleDayanDLC(enable) {
            dayanDlcEnabled = enable;
            try {
                const wbName = '伊瑟利亚';
                for (const entryName of dayanDlcEntryNames) {
                    await ensureDayanEntry(wbName, entryName, enable);
                }
                console.log('✅ 大炎龙朝 DLC 世界书条目已' + (enable ? '启用' : '禁用'));
            } catch (e) {
                console.error('⚠ 同步大炎龙朝世界书条目失败:', e);
            }
            toggleDayanLocationOptions(enable);
            toggleDayanRaceOption(enable);
            toggleDayanClassOptions(enable);
            toggleDayanSubclassOptions(enable);
            toggleDayanDesc(enable);
            toggleDayanSkillData(enable);
            updateClass();
        }

        async function ensureDayanEntry(wbName, entryName, enable) {
            try {
                const entries = await getWorldbook(wbName);
                let target = entries.find(e => e.name === entryName);
                if (!target) {
                    await createWorldbookEntries(wbName, [{
                        name: entryName,
                        enabled: enable,
                        content: '',
                        strategy: { type: 'constant', keys: [], keys_secondary: { logic: 'and_any', keys: [] }, scan_depth: 'same_as_global' },
                        position: { type: 'before_character_definition', role: 'system', depth: 0, order: 0 },
                        probability: 100,
                        recursion: { prevent_incoming: false, prevent_outgoing: false, delay_until: null },
                        effect: { sticky: null, cooldown: null, delay: null }
                    }]);
                } else {
                    target.enabled = enable;
                    await replaceWorldbook(wbName, entries.map(e => e.name === entryName ? target : e));
                }
            } catch (e) {
                console.error(`确保大炎龙朝条目 ${entryName} 失败:`, e);
                throw e;
            }
        }

        function toggleDayanLocationOptions(show) {
            var locSel = document.getElementById('cc-location');
            var existingGroup = document.querySelector('#cc-location optgroup[label="大炎龙朝"]');
            if (show) {
                if (!existingGroup) {
                    var optgroup = document.createElement('optgroup');
                    optgroup.label = '大炎龙朝';
                    dayanLocationOptions.forEach(function(opt) {
                        var option = document.createElement('option');
                        option.value = opt.value;
                        option.textContent = opt.text;
                        optgroup.appendChild(option);
                    });
                    locSel.appendChild(optgroup);
                }
            } else {
                if (existingGroup) {
                    existingGroup.remove();
                    if (locSel.value && locSel.value.startsWith('大炎龙朝')) {
                        locSel.value = '';
                    }
                }
            }
        }

        function toggleDayanRaceOption(show) {
            var raceSel = document.getElementById('cc-race');
            var existingOption = raceSel.querySelector('option[value="' + dayanRaceOption.value + '"]');
            if (show) {
                if (!existingOption) {
                    var option = document.createElement('option');
                    option.value = dayanRaceOption.value;
                    option.textContent = dayanRaceOption.text;
                    option.setAttribute('data-bonus', dayanRaceOption.dataBonus);
                    raceSel.appendChild(option);
                }
            } else {
                if (existingOption) {
                    existingOption.remove();
                    if (raceSel.value === dayanRaceOption.value) {
                        raceSel.value = '';
                        updateRaceBonus();
                    }
                }
            }
        }

        function toggleDayanClassOptions(show) {
            var classSel = document.getElementById('cc-class');
            var existingGroup = document.querySelector('#cc-class optgroup[label="大炎龙朝"]');
            if (show) {
                if (!existingGroup) {
                    var optgroup = document.createElement('optgroup');
                    optgroup.label = '大炎龙朝';
                    dayanClassOptions.forEach(function(opt) {
                        var option = document.createElement('option');
                        option.value = opt.value;
                        option.textContent = opt.text;
                        option.setAttribute('data-hp', opt.dataHp);
                        option.setAttribute('data-sp', opt.dataSp);
                        option.setAttribute('data-mp', opt.dataMp);
                        optgroup.appendChild(option);
                    });
                    classSel.appendChild(optgroup);
                }
            } else {
                if (existingGroup) {
                    existingGroup.remove();
                    if (classSel.value && dayanClassOptions.some(o => o.value === classSel.value)) {
                        classSel.value = '';
                        updateClass();
                    }
                }
            }
        }

        function toggleDayanSubclassOptions(show) {
            var sub1Sel = document.getElementById('cc-subclass1');
            var sub2Sel = document.getElementById('cc-subclass2');
            var subSels = [sub1Sel, sub2Sel];

            subSels.forEach(function(sel) {
                var existingOptions = sel.querySelectorAll('option[data-dayan="true"]');
                if (show) {
                    if (existingOptions.length === 0) {
                        dayanClassOptions.forEach(function(opt) {
                            var option = document.createElement('option');
                            option.value = opt.value;
                            option.textContent = opt.text;
                            option.setAttribute('data-dayan', 'true');
                            sel.appendChild(option);
                        });
                    }
                } else {
                    existingOptions.forEach(function(opt) { opt.remove(); });
                    if (dayanClassOptions.some(o => o.value === sel.value)) {
                        sel.value = '';
                    }
                }
            });
        }

        function toggleDayanSkillData(enable) {
            if (enable) {
                for (var job in dayanSkillData) {
                    if (!dbSkills[job]) {
                        dbSkills[job] = dayanSkillData[job];
                    }
                }
            } else {
                for (var job in dayanSkillData) {
                    delete dbSkills[job];
                }
            }
            if (!enable) {
                var classSel = document.getElementById('cc-class');
                if (classSel.value && dayanSkillData.hasOwnProperty(classSel.value)) {
                    classSel.value = '';
                    updateClass();
                }
            }
        }

        function toggleDayanDesc(show) {
            var descDiv = document.getElementById('dayan-dlc-desc');
            if (show) {
                descDiv.style.display = 'block';
                descDiv.innerHTML = `
                    <b>🔥 大炎龙朝背景概述</b><br><br>
                    <b>位置：</b>乌尔坎大陆极东，被火山裂谷与大陆主体隔绝的半岛（龙大陆）。<br>
                    <b>国体：</b>龙脉共治制——皇帝为龙脉之首，以血契统御天下。<br>
                    <b>种族：</b>炎脉龙裔（炎祖瓦尔格里姆以龙血改造人类的后裔），约八千万人口。<br>
                    <b>阶级：</b>龙血九品——瞳色决定阶级，从赤金瞳皇帝到黑瞳无血奴籍。<br>
                    <b>选官：</b>龙脉试——融合科举与血脉测试的三关选拔制度。<br>
                    <b>宗教：</b>龙道，炎祖崇拜，分炎宗/脉宗/灰宗三支。<br>
                    <b>特色职业：</b>炎术士（火焰魔法）、炎祖祭司（神术治愈）、炎脉武士（龙血近战）、铁冠卫（重装战阵）。<br>
                    <b>当前局势：</b>圣光历1497年，龙脉异变，炎祖心炉变色，三子夺嫡，南岭发现先民传送门遗迹。<br>
                    <br>详细设定已同步至世界书条目，可在酒馆世界书中查看。
                `;
            } else {
                descDiv.style.display = 'none';
            }
        }

        // ============================================================
        //  🌑 终焉纪元 (IF线) DLC 逻辑
        // ============================================================
        var apocalypseDlcEnabled = false;
        var apocalypseDlcEntryNames = [
            '[DLC]魔王胜利IF线/终焉纪元',
            '[DLC]魔王胜利IF线/终焉纪元/七大统领',
            '[DLC]魔王胜利IF线/终焉纪元/统治下的众生相',
            '[DLC]魔王胜利IF线/终焉纪元/魔王奥姆尼斯',
            '[DLC]魔王胜利IF线/终焉纪元/第四代英灵'
        ];

        // 终焉纪元模式下需要过滤关闭的世界书关键词（模糊匹配条目名）
        var apocalypseFilterKeywords = ['体系', '组织', '势力', '地点', '秘境', '区域速览', 'NPC速览'];

        async function toggleApocalypseDLC(enable) {
            apocalypseDlcEnabled = enable;
            try {
                const wbName = '伊瑟利亚';
                for (const entryName of apocalypseDlcEntryNames) {
                    await ensureApocalypseEntry(wbName, entryName, enable);
                }
                console.log('✅ 终焉纪元 DLC 世界书条目已' + (enable ? '启用' : '禁用'));
            } catch (e) {
                console.error('⚠ 同步终焉纪元世界书条目失败:', e);
            }
            toggleApocalypseDesc(enable);
            toggleApocalypseBlessings(enable);
            // 启用/禁用终焉纪元时，同步过滤无关的世界书条目
            await toggleApocalypseWorldbookFilter(enable);
            if (enable) {
                // 切换世界时期为决战期（IF线默认）
                var eraSel = document.getElementById('cc-era');
                if (eraSel) {
                    eraSel.value = '决战期';
                    updateEraDetail();
                }
                // 自动选择勇者命格（残缺）
                var blessSel = document.getElementById('cc-blessing-type');
                if (blessSel) {
                    blessSel.value = '勇者命格（残缺）';
                    updateBlessingDetail();
                }
            } else {
                // 恢复默认加护
                var blessSel = document.getElementById('cc-blessing-type');
                if (blessSel && blessSel.value.indexOf('（残缺）') !== -1) {
                    blessSel.value = '无';
                    updateBlessingDetail();
                }
            }
        }

        function toggleApocalypseBlessings(show) {
            var group = document.getElementById('apocalypse-blessings');
            if (!group) return;
            // 切换终焉命格的显示/隐藏
            group.style.display = show ? 'block' : 'none';
            // 切换所有其他加护分组的显示/隐藏
            var select = document.getElementById('cc-blessing-type');
            var allGroups = select.querySelectorAll('optgroup');
            allGroups.forEach(function(g) {
                if (g.id === 'apocalypse-blessings') return;
                g.style.display = show ? 'none' : '';
            });
            // 切换"无加护"选项的可见性
            var noBless = select.querySelector('option[value="无"]');
            if (noBless) {
                noBless.style.display = show ? 'none' : '';
            }
        }

        async function toggleApocalypseWorldbookFilter(disableMatched) {
            // 根据关键词模糊匹配世界书条目名，禁用或启用匹配的条目
            try {
                const wbName = '伊瑟利亚';
                const entries = await getWorldbook(wbName);
                if (!entries || !Array.isArray(entries)) {
                    console.warn('⚠ 终焉纪元世界书过滤: 未获取到世界书条目');
                    return;
                }

                var changed = false;
                var matchedCount = 0;
                // 统计总条目数用于调试
                console.log('🔍 终焉纪元世界书过滤: 扫描 ' + entries.length + ' 条条目，关键词: ' + apocalypseFilterKeywords.join(', '));

                for (var i = 0; i < entries.length; i++) {
                    var entry = entries[i];
                    var name = entry.name || '';

                    // 跳过DLC自身条目（不参与过滤）
                    var isDlcEntry = false;
                    for (var k = 0; k < apocalypseDlcEntryNames.length; k++) {
                        if (name === apocalypseDlcEntryNames[k]) {
                            isDlcEntry = true;
                            break;
                        }
                    }
                    if (isDlcEntry) continue;

                    // 模糊匹配：条目名是否包含任一关键词
                    var shouldFilter = false;
                    for (var j = 0; j < apocalypseFilterKeywords.length; j++) {
                        if (name.indexOf(apocalypseFilterKeywords[j]) !== -1) {
                            shouldFilter = true;
                            console.log('  匹配: [' + name + '] → 含关键词「' + apocalypseFilterKeywords[j] + '」');
                            break;
                        }
                    }

                    if (shouldFilter) {
                        // disableMatched=true → 关闭(禁用)；false → 恢复(启用)
                        var newEnabled = !disableMatched;
                        if (entry.enabled !== newEnabled) {
                            entry.enabled = newEnabled;
                            changed = true;
                            matchedCount++;
                        }
                    }
                }

                if (changed) {
                    await replaceWorldbook(wbName, entries);
                    console.log('✅ 终焉纪元世界书过滤: 已' + (disableMatched ? '禁用' : '恢复') + ' ' + matchedCount + ' 条匹配条目');
                } else {
                    console.log('ℹ️ 终焉纪元世界书过滤: 无匹配条目需要变更（共扫描 ' + entries.length + ' 条）');
                    // 列出所有条目名方便调试
                    if (entries.length > 0) {
                        console.log('  现有条目:', entries.map(function(e) { return e.name; }).join(', '));
                    }
                }
            } catch (e) {
                console.error('⚠ 终焉纪元世界书过滤失败:', e);
            }
        }

        async function ensureApocalypseEntry(wbName, entryName, enable) {
            try {
                const entries = await getWorldbook(wbName);
                let target = entries.find(e => e.name === entryName);
                if (!target) {
                    await createWorldbookEntries(wbName, [{
                        name: entryName,
                        enabled: enable,
                        content: '',
                        strategy: { type: 'constant', keys: [], keys_secondary: { logic: 'and_any', keys: [] }, scan_depth: 'same_as_global' },
                        position: { type: 'before_character_definition', role: 'system', depth: 0, order: 0 },
                        probability: 100,
                        recursion: { prevent_incoming: false, prevent_outgoing: false, delay_until: null },
                        effect: { sticky: null, cooldown: null, delay: null }
                    }]);
                } else {
                    target.enabled = enable;
                    await replaceWorldbook(wbName, entries.map(e => e.name === entryName ? target : e));
                }
            } catch (e) {
                console.error(`确保终焉纪元条目 ${entryName} 失败:`, e);
                throw e;
            }
        }

        function toggleApocalypseDesc(show) {
            var descDiv = document.getElementById('apocalypse-dlc-desc');
            if (show) {
                descDiv.style.display = 'block';
                descDiv.innerHTML = `
                    <b>🌑 终焉纪元 — IF线世界设定</b><br><br>
                    <b>世界线分歧点：</b>圣光历1500年，第五代魔王奥姆尼斯降世。四位传奇存在在莫尔加纳讨伐战中失败。<br>
                    <b>当前时间：</b>圣光历1800年（讨伐失败三百年后）。<br>
                    <b>世界现状：</b>伊瑟利亚主大陆表面维持和平与繁荣，实质已沦为魔王的牧场。各国政权作为傀儡继续运转，全大陆被统一的"渊神"信仰覆盖。<br>
                    <b>统治者：</b>奥姆尼斯（第五代魔王），现以"渊神"之名作为现人神统治世界。<br><br>
                    <b>核心事件·信仰篡夺与封神：</b><br>
                    · 讨伐战结局：四传奇战死。奥姆尼斯剥离魔女命格，重塑为"魔王命格"。未发动焦土战争，而是率领魔族高层对各国统治阶层进行定点精神干涉与洗脑。<br>
                    · 统治策略：奥姆尼斯自认世界代行者，强迫旧政权高层臣服，建立"深渊教廷"。将旧有神明打为伪神，全面抹杀旧教信仰。<br>
                    · 三百年演变：通过强制传教、修改历史、血统改造，经过十代人的时间将魔王信仰根植于大陆平民。圣光历1800年，奥姆尼斯凭借庞大信徒基数成功凝聚神格，晋升为神界公认的"常神"。<br><br>
                    <b>旧世界残局：</b><br>
                    · 神圣渊印帝国（原奥尔德南）：皇室沦为教廷执行机构，魔导科技与深渊神术结合量产"圣卫"。<br>
                    · 阿尔比恩：彻底丧失主权沦为帝国行省，白崖修道院改为最大深渊神学院。<br>
                    · 卡兰蒂亚：垄断海上贸易，但一半利润作为"什一税"上缴教廷。<br>
                    · 希尔凡蒂尔：精灵被划定为"低等罪民"，静壁结界改为向内囚禁。<br>
                    · 多尔海姆：矮人全族沦为打造神殿器物的苦工。<br>
                    · 艾瑟尔邦联：浮岛被锁链锚定在帝都上空，翼民被剥夺飞行权。<br>
                    · 尼弗海姆：龙裔因拒绝信仰被屠杀至濒临灭绝，极北冻土成为大陆唯一的无神区。<br><br>
                    <b>反抗军（余烬）：</b><br>
                    旧神的残存信徒、冒险者公会的地下转入者、逃亡的亚人组成松散联盟。他们在下水道、废矿和莫尔加纳边缘苟延残喘，试图唤醒本源意志的注视。<br>
                    <br><b>⚠️ 本源加护变更：</b>启用终焉纪元后，加护系统将强制锁定为IF线专属的<b>五枚残缺命格</b>（狂战/贤者/圣女/神射/勇者），原有所有常规加护与命格将被完全替换。它们被设计为必须共存的闭环——缺乏任何一环，小队战力将断崖式下跌。<br>
                    <br>详细设定已同步至世界书条目，可在酒馆世界书中查看。
                `;
            } else {
                descDiv.style.display = 'none';
            }
        }

        (function initDLCs() {
            toggleMeimeiDLC(false);
            toggleDayanDLC(false);
            toggleApocalypseDLC(false);
        })();
    </script>
</body>
</html>
```
