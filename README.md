<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>旅行行李打包確認清單 🧳✨</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts: Noto Sans TC 與 Zen Maru Gothic 增添圓潤可愛感 -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&family=Zen+Maru+Gothic:wght@500;700&display=swap" rel="stylesheet">
    <!-- 引入 Phosphor Icons 可愛圓潤圖示 -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Zen Maru Gothic"', '"Noto Sans TC"', 'sans-serif'],
                    },
                    colors: {
                        milk: {
                            50: '#FDFBF9',
                            100: '#F8F2EC',
                            200: '#EFE3D6',
                            300: '#E2CEBA',
                            400: '#CCAFA0',
                            500: '#B08D79',
                            600: '#8C6B58',
                            700: '#6E5242',
                            800: '#523C30',
                        },
                        sakura: {
                            50: '#FFF7F9',
                            100: '#FFEBF0',
                            200: '#FFD6E0',
                            300: '#FFB5C8',
                            400: '#F78DA7',
                            500: '#E56B88',
                            600: '#C94E6B',
                        }
                    },
                    boxShadow: {
                        'soft': '0 6px 20px -4px rgba(176, 141, 121, 0.14)',
                        'nav': '0 -4px 20px rgba(176, 141, 121, 0.12)',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #FDFBF9;
            color: #523C30;
            -webkit-tap-highlight-color: transparent;
        }
        /* 隱藏水平捲軸但保留滑動功能 */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* 勾選動畫 */
        @keyframes popCheck {
            0% { transform: scale(0.8); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }
        .check-pop {
            animation: popCheck 0.22s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
    </style>
</head>
<body class="min-h-screen pb-28 select-none">

    <!-- 頂部奶茶櫻花漸層卡片區 (Sticky Header) -->
    <header class="sticky top-0 z-30 bg-gradient-to-b from-sakura-100/95 via-milk-100/95 to-milk-50/95 backdrop-blur-md border-b border-milk-200/70 shadow-sm">
        <div class="max-w-lg mx-auto px-4 pt-4 pb-3">
            <!-- 標題與功能列 -->
            <div class="flex items-center justify-between mb-3">
                <div class="flex items-center gap-2.5">
                    <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-sakura-400 to-sakura-500 text-white flex items-center justify-center shadow-sm">
                        <i class="ph-fill ph-suitcase-rolling text-2xl"></i>
                    </div>
                    <div>
                        <h1 class="text-lg font-bold text-milk-800 tracking-wide flex items-center gap-1.5">
                            出發！行李打包清單
                            <span class="text-xs font-medium px-2 py-0.5 rounded-full bg-sakura-200/80 text-sakura-600">自動儲存</span>
                        </h1>
                        <p class="text-xs text-milk-600">逐項確認不遺漏，輕鬆快樂去旅行 🌸</p>
                    </div>
                </div>

                <!-- 新增與重置按鈕 -->
                <div class="flex items-center gap-1.5">
                    <button onclick="openAddModal()" class="p-2.5 rounded-2xl bg-sakura-500 text-white hover:bg-sakura-600 active:scale-95 transition shadow-sm flex items-center gap-1 text-xs font-bold" title="新增自訂項目">
                        <i class="ph-bold ph-plus text-base"></i>
                        <span class="hidden sm:inline">新增</span>
                    </button>
                    <button onclick="openResetModal()" class="p-2.5 rounded-2xl bg-white text-milk-600 border border-milk-200 hover:bg-milk-100 active:scale-95 transition shadow-sm" title="重置全部勾選">
                        <i class="ph-bold ph-arrow-counter-clockwise text-base"></i>
                    </button>
                </div>
            </div>

            <!-- 打包總進度卡片 -->
            <div class="bg-white/90 rounded-2xl p-3 border border-milk-200/80 shadow-soft mb-3">
                <div class="flex items-center justify-between text-xs font-bold mb-1.5">
                    <span class="text-milk-700 flex items-center gap-1">
                        <i class="ph-fill ph-sparkle text-sakura-400 text-sm"></i>
                        總打包進度
                    </span>
                    <div class="flex items-center gap-2">
                        <span id="progress-count" class="text-milk-600">已勾選 0 / 總共 91 項</span>
                        <span id="progress-percent" class="px-2 py-0.5 rounded-full bg-sakura-100 text-sakura-600 font-bold">0%</span>
                    </div>
                </div>
                <!-- 進度條 -->
                <div class="w-full h-3 bg-milk-100 rounded-full overflow-hidden p-0.5 border border-milk-200/50">
                    <div id="progress-bar" class="h-full rounded-full bg-gradient-to-r from-sakura-300 via-sakura-400 to-sakura-500 transition-all duration-500 ease-out" style="width: 0%"></div>
                </div>
            </div>

            <!-- 篩選列：只看未打包 + 搜尋框 -->
            <div class="flex items-center justify-between gap-2">
                <!-- 搜尋小框 -->
                <div class="relative flex-1">
                    <i class="ph ph-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-milk-400 text-sm"></i>
                    <input type="text" id="search-input" oninput="handleSearch(this.value)" placeholder="搜尋物品（如：充電線、牙套...）"
                        class="w-full pl-8 pr-7 py-1.5 text-xs bg-white/90 border border-milk-200 rounded-xl text-milk-800 placeholder-milk-400 focus:outline-none focus:border-sakura-400 transition">
                    <button id="clear-search-btn" onclick="clearSearch()" class="hidden absolute right-2 top-1/2 -translate-y-1/2 text-milk-400 hover:text-milk-600">
                        <i class="ph-fill ph-x-circle text-sm"></i>
                    </button>
                </div>

                <!-- 只看未打包開關 -->
                <button id="unpacked-toggle" onclick="toggleUnpackedFilter()"
                    class="shrink-0 flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold border transition active:scale-95 bg-white text-milk-600 border-milk-200">
                    <i id="unpacked-icon" class="ph ph-eye text-sm text-sakura-500"></i>
                    <span>只看未打包</span>
                </button>
            </div>
        </div>
    </header>

    <!-- 主內容區：分類卡片列表 -->
    <main id="checklist-container" class="max-w-lg mx-auto px-4 pt-3 space-y-4">
        <!-- 由 JavaScript 動態渲染 -->
    </main>

    <!-- 全部完成慶祝橫幅 (預設隱藏) -->
    <div id="all-done-banner" class="hidden max-w-lg mx-auto px-4 mt-6">
        <div class="bg-gradient-to-r from-sakura-100 to-milk-100 border border-sakura-200 rounded-3xl p-5 text-center shadow-soft">
            <div class="text-3xl mb-1">🎉🧳✨</div>
            <h3 class="text-base font-bold text-sakura-600">太棒了！行李全部打包完成！</h3>
            <p class="text-xs text-milk-600 mt-1">記得再確認一次護照、手機與隨身行動電源，祝旅途平安愉快！</p>
        </div>
    </div>

    <!-- 底部固定快速分類導覽列 (仿京都旅行攻略底部膠囊導覽) -->
    <nav class="fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-milk-200/80 shadow-nav pb-safe">
        <div class="max-w-lg mx-auto px-2 py-2.5">
            <div id="category-tabs" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-1">
                <!-- 由 JavaScript 動態渲染分類膠囊按鈕 -->
            </div>
        </div>
    </nav>

    <!-- 新增自訂項目 Modal -->
    <div id="add-modal" class="hidden fixed inset-0 z-50 bg-milk-800/40 backdrop-blur-xs flex items-end sm:items-center justify-center p-4">
        <div class="bg-white w-full max-w-md rounded-3xl p-5 border border-milk-200 shadow-xl transform transition-all">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-base font-bold text-milk-800 flex items-center gap-2">
                    <span class="w-7 h-7 rounded-xl bg-sakura-100 text-sakura-500 flex items-center justify-center">
                        <i class="ph-bold ph-plus"></i>
                    </span>
                    新增自訂打包項目
                </h3>
                <button onclick="closeAddModal()" class="p-1.5 rounded-full text-milk-400 hover:bg-milk-100">
                    <i class="ph-bold ph-x text-lg"></i>
                </button>
            </div>

            <div class="space-y-3">
                <div>
                    <label class="block text-xs font-bold text-milk-700 mb-1">選擇分類</label>
                    <select id="new-item-category" class="w-full px-3.5 py-2.5 rounded-2xl bg-milk-50 border border-milk-200 text-sm text-milk-800 focus:outline-none focus:border-sakura-400">
                        <option value="makeup">💄 化妝品 & 髮型</option>
                        <option value="skincare">🧴 保養品 & 盥洗日常</option>
                        <option value="sleep">💤 睡覺用品</option>
                        <option value="clothes">👗 衣服 & 配件</option>
                        <option value="health">💊 衛生 & 保健</option>
                        <option value="tech">🔌 3C & 飛航規定</option>
                    </select>
                </div>

                <div>
                    <label class="block text-xs font-bold text-milk-700 mb-1">物品名稱</label>
                    <input type="text" id="new-item-name" placeholder="例如：護照、日幣、折疊傘..."
                        class="w-full px-3.5 py-2.5 rounded-2xl bg-milk-50 border border-milk-200 text-sm text-milk-800 focus:outline-none focus:border-sakura-400">
                </div>

                <div>
                    <label class="block text-xs font-bold text-milk-700 mb-1">貼心提醒標籤（選填）</label>
                    <input type="text" id="new-item-badge" placeholder="例如：須隨身攜帶、放隨身小包..."
                        class="w-full px-3.5 py-2.5 rounded-2xl bg-milk-50 border border-milk-200 text-sm text-milk-800 focus:outline-none focus:border-sakura-400">
                </div>
            </div>

            <div class="flex gap-2.5 mt-5">
                <button onclick="closeAddModal()" class="flex-1 py-2.5 rounded-2xl bg-milk-100 text-milk-700 text-sm font-bold hover:bg-milk-200 transition">
                    取消
                </button>
                <button onclick="addNewItem()" class="flex-1 py-2.5 rounded-2xl bg-sakura-500 text-white text-sm font-bold hover:bg-sakura-600 shadow-sm transition">
                    加入清單
                </button>
            </div>
        </div>
    </div>

    <!-- 重置勾選確認 Modal (不使用原生 confirm) -->
    <div id="reset-modal" class="hidden fixed inset-0 z-50 bg-milk-800/40 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-sm rounded-3xl p-5 border border-milk-200 shadow-xl text-center">
            <div class="w-12 h-12 rounded-2xl bg-sakura-100 text-sakura-500 flex items-center justify-center mx-auto mb-3">
                <i class="ph-fill ph-warning-circle text-2xl"></i>
            </div>
            <h3 class="text-base font-bold text-milk-800">確定要清空所有勾選紀錄嗎？</h3>
            <p class="text-xs text-milk-600 mt-1.5 leading-relaxed">所有已打包的勾勾都會恢復為未勾選狀態，方便下次旅行重新開始打包。</p>
            <div class="flex gap-2.5 mt-5">
                <button onclick="closeResetModal()" class="flex-1 py-2.5 rounded-2xl bg-milk-100 text-milk-700 text-sm font-bold hover:bg-milk-200 transition">
                    先不要
                </button>
                <button onclick="confirmReset()" class="flex-1 py-2.5 rounded-2xl bg-sakura-500 text-white text-sm font-bold hover:bg-sakura-600 shadow-sm transition">
                    確定重置
                </button>
            </div>
        </div>
    </div>

    <!-- 刪除單項確認 Modal -->
    <div id="delete-modal" class="hidden fixed inset-0 z-50 bg-milk-800/40 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-sm rounded-3xl p-5 border border-milk-200 shadow-xl text-center">
            <div class="w-12 h-12 rounded-2xl bg-red-50 text-red-500 flex items-center justify-center mx-auto mb-3">
                <i class="ph-fill ph-trash text-2xl"></i>
            </div>
            <h3 class="text-base font-bold text-milk-800">確定要刪除此項目？</h3>
            <p id="delete-item-title" class="text-xs font-bold text-sakura-600 mt-1.5"></p>
            <div class="flex gap-2.5 mt-5">
                <button onclick="closeDeleteModal()" class="flex-1 py-2.5 rounded-2xl bg-milk-100 text-milk-700 text-sm font-bold hover:bg-milk-200 transition">
                    保留
                </button>
                <button onclick="confirmDelete()" class="flex-1 py-2.5 rounded-2xl bg-red-500 text-white text-sm font-bold hover:bg-red-600 shadow-sm transition">
                    刪除
                </button>
            </div>
        </div>
    </div>

    <!-- 輕量提示 Toast -->
    <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-opacity duration-300">
        <div id="toast-msg" class="px-4 py-2 rounded-full bg-milk-800/90 text-white text-xs font-bold shadow-lg backdrop-blur-xs">
            提示訊息
        </div>
    </div>

    <script>
        // 儲存鍵名
        const STORAGE_KEY = 'cute_travel_packing_list_v1';

        // 分類設定資料
        const CATEGORIES = [
            { id: 'all', name: '全部', icon: 'ph-squares-four', emoji: '✨', color: 'bg-sakura-100 text-sakura-600' },
            { id: 'makeup', name: '化妝品', icon: 'ph-sparkle', emoji: '💄', fullTitle: '化妝品 & 髮型', color: 'bg-pink-100 text-pink-600' },
            { id: 'skincare', name: '保養品', icon: 'ph-drop', emoji: '🧴', fullTitle: '保養品 & 盥洗日常', color: 'bg-amber-100 text-amber-700' },
            { id: 'sleep', name: '睡覺用品', icon: 'ph-moon-stars', emoji: '💤', fullTitle: '睡覺用品', color: 'bg-indigo-100 text-indigo-600' },
            { id: 'clothes', name: '衣服', icon: 'ph-t-shirt', emoji: '👗', fullTitle: '衣服 & 配件', color: 'bg-rose-100 text-rose-600' },
            { id: 'health', name: '衛生', icon: 'ph-first-aid', emoji: '💊', fullTitle: '衛生 & 保健', color: 'bg-emerald-100 text-emerald-700' },
            { id: 'tech', name: '3C', icon: 'ph-plug-charging', emoji: '🔌', fullTitle: '3C & 飛航規定', color: 'bg-sky-100 text-sky-700' }
        ];

        // 完整去重後的 91 項初始清單
        const DEFAULT_ITEMS = [
            // 1. 化妝品 & 髮型 (19項)
            { id: 'm1', cat: 'makeup', text: '防曬', checked: false },
            { id: 'm2', cat: 'makeup', text: '粉底', checked: false },
            { id: 'm3', cat: 'makeup', text: '化妝海綿', checked: false },
            { id: 'm4', cat: 'makeup', text: '遮瑕', checked: false },
            { id: 'm5', cat: 'makeup', text: '蜜粉', checked: false },
            { id: 'm6', cat: 'makeup', text: '蜜粉刷', checked: false },
            { id: 'm7', cat: 'makeup', text: '眉筆', checked: false },
            { id: 'm8', cat: 'makeup', text: '螺旋刷', checked: false },
            { id: 'm9', cat: 'makeup', text: '眼影刷', checked: false },
            { id: 'm10', cat: 'makeup', text: '眼線刷', checked: false },
            { id: 'm11', cat: 'makeup', text: '眼影盤', checked: false },
            { id: 'm12', cat: 'makeup', text: '亮片盤', checked: false },
            { id: 'm13', cat: 'makeup', text: '口紅', checked: false },
            { id: 'm14', cat: 'makeup', text: '香水', checked: false },
            { id: 'm15', cat: 'makeup', text: '睫毛夾', checked: false },
            { id: 'm16', cat: 'makeup', text: '睫毛膏', checked: false },
            { id: 'm17', cat: 'makeup', text: '髮雕', checked: false },
            { id: 'm18', cat: 'makeup', text: '電棒捲', checked: false },
            { id: 'm19', cat: 'makeup', text: '離子夾', checked: false },

            // 2. 保養品 & 盥洗日常 (32項)
            { id: 's1', cat: 'skincare', text: '卸妝油/膏', checked: false },
            { id: 's2', cat: 'skincare', text: '睫毛卸除', checked: false },
            { id: 's3', cat: 'skincare', text: '洗面乳', checked: false },
            { id: 's4', cat: 'skincare', text: '清潔泥膜', checked: false },
            { id: 's5', cat: 'skincare', text: '保濕面膜', checked: false },
            { id: 's6', cat: 'skincare', text: '化妝水', checked: false },
            { id: 's7', cat: 'skincare', text: '化妝棉', checked: false },
            { id: 's8', cat: 'skincare', text: '精華液', checked: false },
            { id: 's9', cat: 'skincare', text: '眼霜', checked: false },
            { id: 's10', cat: 'skincare', text: '面霜', checked: false },
            { id: 's11', cat: 'skincare', text: '梳子', checked: false },
            { id: 's12', cat: 'skincare', text: '髮油', checked: false },
            { id: 's13', cat: 'skincare', text: '髮香水', checked: false },
            { id: 's14', cat: 'skincare', text: '護髮乳', checked: false },
            { id: 's15', cat: 'skincare', text: '吹風機', checked: false },
            { id: 's16', cat: 'skincare', text: '髮圈', checked: false },
            { id: 's17', cat: 'skincare', text: '大髮夾', checked: false },
            { id: 's18', cat: 'skincare', text: '牙套', checked: false },
            { id: 's19', cat: 'skincare', text: '牙套保護盒', checked: false },
            { id: 's20', cat: 'skincare', text: '牙刷', checked: false },
            { id: 's21', cat: 'skincare', text: '牙線', checked: false },
            { id: 's22', cat: 'skincare', text: '眼鏡', checked: false },
            { id: 's23', cat: 'skincare', text: '隱形眼鏡/夾子', checked: false },
            { id: 's24', cat: 'skincare', text: '爽身噴霧', checked: false },
            { id: 's25', cat: 'skincare', text: '面膜儀', checked: false },
            { id: 's26', cat: 'skincare', text: '洗臉巾', checked: false },
            { id: 's27', cat: 'skincare', text: '洗衣精', checked: false },
            { id: 's28', cat: 'skincare', text: '身體乳', checked: false },
            { id: 's29', cat: 'skincare', text: '沐浴油', checked: false },
            { id: 's30', cat: 'skincare', text: '私密清洗', checked: false },
            { id: 's31', cat: 'skincare', text: '私密油', checked: false },
            { id: 's32', cat: 'skincare', text: '臉部油', checked: false },

            // 3. 睡覺用品 (10項)
            { id: 'sl1', cat: 'sleep', text: '耳塞', checked: false },
            { id: 'sl2', cat: 'sleep', text: '耳機', checked: false },
            { id: 'sl3', cat: 'sleep', text: '安眠藥', checked: false },
            { id: 'sl4', cat: 'sleep', text: '枕頭套', checked: false },
            { id: 'sl5', cat: 'sleep', text: '小被被', checked: false },
            { id: 'sl6', cat: 'sleep', text: '睡衣', checked: false },
            { id: 'sl7', cat: 'sleep', text: '唇膜', checked: false },
            { id: 'sl8', cat: 'sleep', text: '眼罩', checked: false },
            { id: 'sl9', cat: 'sleep', text: '按摩器', checked: false },
            { id: 'sl10', cat: 'sleep', text: '三多芝麻明', checked: false },

            // 4. 衣服 & 配件 (15項)
            { id: 'c1', cat: 'clothes', text: '內衣', checked: false },
            { id: 'c2', cat: 'clothes', text: '內褲', checked: false },
            { id: 'c3', cat: 'clothes', text: '泳衣', checked: false },
            { id: 'c4', cat: 'clothes', text: '泳鏡', checked: false },
            { id: 'c5', cat: 'clothes', text: '泳帽', checked: false },
            { id: 'c6', cat: 'clothes', text: '上衣', checked: false },
            { id: 'c7', cat: 'clothes', text: '下身', checked: false },
            { id: 'c8', cat: 'clothes', text: '襪子', checked: false },
            { id: 'c9', cat: 'clothes', text: '跑鞋', checked: false },
            { id: 'c10', cat: 'clothes', text: '運動衣/褲', checked: false },
            { id: 'c11', cat: 'clothes', text: '袖套/頭巾', checked: false },
            { id: 'c12', cat: 'clothes', text: '帽子', checked: false },
            { id: 'c13', cat: 'clothes', text: '拖鞋', checked: false },
            { id: 'c14', cat: 'clothes', text: '衣架/涼衣繩', checked: false },
            { id: 'c15', cat: 'clothes', text: '襪子穿洗衣精', checked: false },

            // 5. 衛生 & 保健 (7項)
            { id: 'h1', cat: 'health', text: '飯前營養品', checked: false },
            { id: 'h2', cat: 'health', text: '飯後營養品', checked: false },
            { id: 'h3', cat: 'health', text: '藥品', checked: false },
            { id: 'h4', cat: 'health', text: '衛生棉', checked: false },
            { id: 'h5', cat: 'health', text: '生理褲', checked: false },
            { id: 'h6', cat: 'health', text: '過碳酸鈉', checked: false },
            {
                id: 'h7',
                cat: 'health',
                text: '小剪刀',
                checked: false,
                badge: '須放託運行李',
                badgeType: 'warning',
                note: '尖銳物品不可隨身手提上機，請務必放入託運行李箱中 ✂️'
            },

            // 6. 3C & 飛航規定 (8項)
            { id: 't1', cat: 'tech', text: '延長線', checked: false },
            { id: 't2', cat: 'tech', text: '充電線（2條）', checked: false },
            {
                id: 't3',
                cat: 'tech',
                text: '耳機（藍牙耳機與充電盒亦須隨身手提）',
                checked: false,
                badge: '✈️ 須隨身手提',
                badgeType: 'info',
                note: '內含鋰電池，請放入隨身包包，不可託運'
            },
            { id: 't4', cat: 'tech', text: '手錶充電線', checked: false },
            { id: 't5', cat: 'tech', text: '行動電源充電線', checked: false },
            {
                id: 't6',
                cat: 'tech',
                text: '行動電源（限帶 2 個（160Wh 以下）、端子須絕緣保護、嚴禁放頭頂置物櫃且機上禁用禁充。）',
                checked: false,
                badge: '⚠️ 飛航安全必看',
                badgeType: 'danger',
                note: '僅限隨身攜帶（禁託運）、放座位前方/隨身包、機上全程禁止使用與充電'
            },
            { id: 't7', cat: 'tech', text: '平板', checked: false, badge: '建議隨身手提', badgeType: 'info' },
            { id: 't8', cat: 'tech', text: '充電頭', checked: false }
        ];

        // 應用程式狀態
        let items = [];
        let activeCategory = 'all';
        let onlyUnpacked = false;
        let searchQuery = '';
        let itemToDeleteId = null;

        // 初始化載入資料
        function loadData() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    items = JSON.parse(saved);
                } else {
                    items = JSON.parse(JSON.stringify(DEFAULT_ITEMS));
                    saveData();
                }
            } catch (e) {
                console.error('讀取儲存資料失敗:', e);
                items = JSON.parse(JSON.stringify(DEFAULT_ITEMS));
            }
        }

        // 儲存資料至 localStorage
        function saveData() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
            } catch (e) {
                console.error('儲存資料失敗:', e);
            }
        }

        // 顯示輕提示
        let toastTimer = null;
        function showToast(message) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-msg');
            toastMsg.textContent = message;
            toast.classList.remove('opacity-0');
            toast.classList.add('opacity-100');

            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.remove('opacity-100');
                toast.classList.add('opacity-0');
            }, 1800);
        }

        // 更新總進度條
        function updateProgress() {
            const total = items.length;
            const checked = items.filter(i => i.checked).length;
            const percent = total === 0 ? 0 : Math.round((checked / total) * 100);

            document.getElementById('progress-count').textContent = `已勾選 ${checked} / 總共 ${total} 項`;
            document.getElementById('progress-percent').textContent = `${percent}%`;
            document.getElementById('progress-bar').style.width = `${percent}%`;

            const banner = document.getElementById('all-done-banner');
            if (total > 0 && checked === total) {
                banner.classList.remove('hidden');
            } else {
                banner.classList.add('hidden');
            }
        }

        // 渲染底部快速分類切換膠囊
        function renderCategoryTabs() {
            const container = document.getElementById('category-tabs');
            container.innerHTML = CATEGORIES.map(cat => {
                const isActive = activeCategory === cat.id;
                const catItems = cat.id === 'all' ? items : items.filter(i => i.cat === cat.id);
                const catUnpacked = catItems.filter(i => !i.checked).length;

                return `
                    <button onclick="selectCategory('${cat.id}')"
                        class="shrink-0 flex items-center gap-1.5 px-3.5 py-2 rounded-2xl text-xs font-bold transition-all active:scale-95 ${
                            isActive
                                ? 'bg-gradient-to-r from-sakura-400 to-sakura-500 text-white shadow-sm'
                                : 'bg-milk-50 text-milk-700 hover:bg-milk-100 border border-milk-200/70'
                        }">
                        <span>${cat.emoji}</span>
                        <span>${cat.name}</span>
                        <span class="px-1.5 py-0.2 rounded-full text-[10px] ${
                            isActive
                                ? 'bg-white/25 text-white'
                                : (catUnpacked === 0 ? 'bg-emerald-100 text-emerald-700' : 'bg-milk-200/70 text-milk-600')
                        }">
                            ${catUnpacked === 0 ? '✓' : catUnpacked}
                        </span>
                    </button>
                `;
            }).join('');
        }

        // 切換分類
        function selectCategory(catId) {
            activeCategory = catId;
            renderCategoryTabs();
            renderChecklist();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // 切換「只看未打包」
        function toggleUnpackedFilter() {
            onlyUnpacked = !onlyUnpacked;
            const btn = document.getElementById('unpacked-toggle');
            const icon = document.getElementById('unpacked-icon');

            if (onlyUnpacked) {
                btn.className = 'shrink-0 flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold border transition active:scale-95 bg-sakura-500 text-white border-sakura-500 shadow-xs';
                icon.className = 'ph-fill ph-eye-slash text-sm text-white';
            } else {
                btn.className = 'shrink-0 flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold border transition active:scale-95 bg-white text-milk-600 border-milk-200';
                icon.className = 'ph ph-eye text-sm text-sakura-500';
            }
            renderChecklist();
        }

        // 搜尋功能
        function handleSearch(val) {
            searchQuery = val.trim().toLowerCase();
            const clearBtn = document.getElementById('clear-search-btn');
            if (searchQuery.length > 0) {
                clearBtn.classList.remove('hidden');
            } else {
                clearBtn.classList.add('hidden');
            }
            renderChecklist();
        }

        function clearSearch() {
            const input = document.getElementById('search-input');
            input.value = '';
            handleSearch('');
        }

        // 切換單一項目勾選狀態
        function toggleItem(id) {
            const item = items.find(i => i.id === id);
            if (!item) return;
            item.checked = !item.checked;
            saveData();
            updateProgress();
            renderCategoryTabs();
            renderChecklist(id);
        }

        // 取得徽章樣式
        function getBadgeHTML(badge, type) {
            if (!badge) return '';
            let style = 'bg-amber-100 text-amber-800 border-amber-200';
            if (type === 'danger') {
                style = 'bg-red-100 text-red-700 border-red-200';
            } else if (type === 'info') {
                style = 'bg-sky-100 text-sky-700 border-sky-200';
            } else if (type === 'warning') {
                style = 'bg-orange-100 text-orange-700 border-orange-200';
            }
            return `<span class="inline-flex items-center px-2 py-0.5 rounded-lg text-[11px] font-bold border ${style}">${badge}</span>`;
        }

        // 渲染主清單卡片
        function renderChecklist(justToggledId = null) {
            const container = document.getElementById('checklist-container');
            const targetCategories = activeCategory === 'all'
                ? CATEGORIES.filter(c => c.id !== 'all')
                : CATEGORIES.filter(c => c.id === activeCategory);

            let html = '';
            let totalVisibleItems = 0;

            targetCategories.forEach(cat => {
                // 該分類下所有項目（計算分類進度用）
                const allCatItems = items.filter(i => i.cat === cat.id);
                const checkedCatCount = allCatItems.filter(i => i.checked).length;

                // 篩選顯示項目
                const visibleItems = allCatItems.filter(item => {
                    if (onlyUnpacked && item.checked) return false;
                    if (searchQuery && !item.text.toLowerCase().includes(searchQuery) && !(item.badge && item.badge.toLowerCase().includes(searchQuery))) {
                        return false;
                    }
                    return true;
                });

                totalVisibleItems += visibleItems.length;

                // 如果在搜尋或只看未打包模式下，該分類沒有符合項目則隱藏該分類卡片
                if (visibleItems.length === 0 && (onlyUnpacked || searchQuery)) {
                    return;
                }

                const isCatComplete = allCatItems.length > 0 && checkedCatCount === allCatItems.length;

                html += `
                    <section class="bg-white rounded-3xl p-4 border border-milk-200/80 shadow-soft transition-all">
                        <!-- 分類卡片標題列 -->
                        <div class="flex items-center justify-between pb-3 mb-2 border-b border-milk-100">
                            <div class="flex items-center gap-2.5">
                                <span class="w-9 h-9 rounded-2xl ${cat.color} flex items-center justify-center text-lg shadow-2xs">
                                    ${cat.emoji}
                                </span>
                                <div>
                                    <h2 class="text-base font-bold text-milk-800">${cat.fullTitle}</h2>
                                    <p class="text-[11px] text-milk-500">已打包 ${checkedCatCount} / ${allCatItems.length} 項</p>
                                </div>
                            </div>
                            <span class="px-2.5 py-1 rounded-full text-xs font-bold ${
                                isCatComplete
                                    ? 'bg-emerald-100 text-emerald-700'
                                    : 'bg-milk-100 text-milk-600'
                            }">
                                ${isCatComplete ? '全部完成 ✓' : `剩 ${allCatItems.length - checkedCatCount} 項`}
                            </span>
                        </div>

                        <!-- 項目列表 -->
                        <div class="divide-y divide-milk-100/80">
                            ${visibleItems.map(item => {
                                const isJustToggled = item.id === justToggledId;
                                return `
                                    <div class="py-3 flex items-start gap-3 group transition-colors ${item.checked ? 'opacity-65' : ''}">
                                        <!-- 可點擊勾選區塊 (加大觸控範圍) -->
                                        <div onclick="toggleItem('${item.id}')" class="flex-1 flex items-start gap-3 cursor-pointer">
                                            <!-- 自訂圓潤勾選框 -->
                                            <div class="mt-0.5 shrink-0 w-6 h-6 rounded-xl border-2 flex items-center justify-center transition-all ${
                                                item.checked
                                                    ? 'bg-sakura-500 border-sakura-500 text-white'
                                                    : 'bg-milk-50 border-milk-300 group-hover:border-sakura-400'
                                            } ${isJustToggled ? 'check-pop' : ''}">
                                                ${item.checked ? '<i class="ph-bold ph-check text-sm"></i>' : ''}
                                            </div>

                                            <!-- 物品文字與提醒徽章 -->
                                            <div class="flex-1 min-w-0">
                                                <div class="flex flex-wrap items-center gap-1.5">
                                                    <span class="text-[15px] leading-snug font-medium break-words transition-all ${
                                                        item.checked ? 'line-through text-milk-400' : 'text-milk-800'
                                                    }">
                                                        ${item.text}
                                                    </span>
                                                    ${getBadgeHTML(item.badge, item.badgeType)}
                                                </div>
                                                ${item.note ? `
                                                    <p class="text-xs mt-1 leading-relaxed px-2.5 py-1.5 rounded-xl ${
                                                        item.badgeType === 'danger'
                                                            ? 'bg-red-50/90 text-red-700 border border-red-100'
                                                            : 'bg-amber-50/90 text-amber-800 border border-amber-100'
                                                    }">
                                                        ${item.note}
                                                    </p>
                                                ` : ''}
                                            </div>
                                        </div>

                                        <!-- 刪除按鈕 -->
                                        <button onclick="openDeleteModal('${item.id}')"
                                            class="shrink-0 p-1.5 rounded-xl text-milk-300 hover:text-red-500 hover:bg-red-50 active:scale-90 transition"
                                            title="刪除此項目">
                                            <i class="ph ph-trash text-base"></i>
                                        </button>
                                    </div>
                                `;
                            }).join('')}
                        </div>
                    </section>
                `;
            });

            // 若篩選後無任何項目
            if (totalVisibleItems === 0) {
                html = `
                    <div class="bg-white rounded-3xl p-8 border border-milk-200/80 text-center shadow-soft">
                        <div class="text-4xl mb-2">🌸</div>
                        <p class="text-sm font-bold text-milk-700">
                            ${onlyUnpacked && !searchQuery ? '這個分類的物品都已經打包完成囉！' : '找不到符合條件的物品'}
                        </p>
                        <p class="text-xs text-milk-500 mt-1">
                            ${onlyUnpacked && !searchQuery ? '切換分類看看其他行李，或關閉「只看未打包」檢視全部' : '試試看其他關鍵字，或點右上角「+」新增物品'}
                        </p>
                    </div>
                `;
            }

            container.innerHTML = html;
        }

        // --- Modal 操作邏輯 ---
        function openAddModal() {
            if (activeCategory !== 'all') {
                document.getElementById('new-item-category').value = activeCategory;
            }
            document.getElementById('new-item-name').value = '';
            document.getElementById('new-item-badge').value = '';
            document.getElementById('add-modal').classList.remove('hidden');
            setTimeout(() => document.getElementById('new-item-name').focus(), 100);
        }

        function closeAddModal() {
            document.getElementById('add-modal').classList.add('hidden');
        }

        function addNewItem() {
            const cat = document.getElementById('new-item-category').value;
            const name = document.getElementById('new-item-name').value.trim();
            const badge = document.getElementById('new-item-badge').value.trim();

            if (!name) {
                showToast('請輸入物品名稱喔！');
                return;
            }

            const newItem = {
                id: 'custom_' + Date.now(),
                cat: cat,
                text: name,
                checked: false,
                badge: badge || null,
                badgeType: badge ? 'warning' : null
            };

            items.push(newItem);
            saveData();
            closeAddModal();
            updateProgress();
            renderCategoryTabs();
            renderChecklist();
            showToast(`已加入「${name}」✨`);
        }

        function openResetModal() {
            document.getElementById('reset-modal').classList.remove('hidden');
        }

        function closeResetModal() {
            document.getElementById('reset-modal').classList.add('hidden');
        }

        function confirmReset() {
            items.forEach(item => item.checked = false);
            saveData();
            closeResetModal();
            updateProgress();
            renderCategoryTabs();
            renderChecklist();
            showToast('已清空所有勾選，可以重新打包囉！🧳');
        }

        function openDeleteModal(id) {
            const item = items.find(i => i.id === id);
            if (!item) return;
            itemToDeleteId = id;
            document.getElementById('delete-item-title').textContent = `「${item.text}」`;
            document.getElementById('delete-modal').classList.remove('hidden');
        }

        function closeDeleteModal() {
            itemToDeleteId = null;
            document.getElementById('delete-modal').classList.add('hidden');
        }

        function confirmDelete() {
            if (!itemToDeleteId) return;
            items = items.filter(i => i.id !== itemToDeleteId);
            saveData();
            closeDeleteModal();
            updateProgress();
            renderCategoryTabs();
            renderChecklist();
            showToast('已刪除該項目');
        }

        // 支援 Enter 鍵送出新增
        document.getElementById('new-item-name').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') addNewItem();
        });

        // 啟動初始化
        window.onload = function() {
            loadData();
            updateProgress();
            renderCategoryTabs();
            renderChecklist();
        };
    </script>
</body>
</html>