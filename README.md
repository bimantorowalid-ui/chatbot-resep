<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chatbot Resep Masakan</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #fff5eb 0%, #fef3c7 100%);
            height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .header {
            background: white;
            padding: 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .header-icon {
            background: #f97316;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }

        .header-text h1 {
            font-size: 24px;
            color: #1f2937;
        }

        .header-text p {
            font-size: 14px;
            color: #6b7280;
        }

        .chat-container {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .message {
            display: flex;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .message.user {
            justify-content: flex-end;
        }

        .message.bot {
            justify-content: flex-start;
        }

        .message-content {
            max-width: 70%;
            padding: 15px 20px;
            border-radius: 15px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .message.user .message-content {
            background: #f97316;
            color: white;
        }

        .message.bot .message-content {
            background: white;
            color: #1f2937;
        }

        .recipe-card {
            margin-top: 10px;
        }

        .recipe-title {
            font-size: 20px;
            font-weight: bold;
            color: #f97316;
            margin-bottom: 10px;
        }

        .recipe-meta {
            display: flex;
            gap: 20px;
            font-size: 14px;
            color: #6b7280;
            margin-bottom: 15px;
        }

        .recipe-section {
            margin-top: 15px;
        }

        .recipe-section h4 {
            font-weight: 600;
            margin-bottom: 10px;
            color: #1f2937;
        }

        .recipe-section ul,
        .recipe-section ol {
            margin-left: 20px;
        }

        .recipe-section li {
            margin-bottom: 8px;
            line-height: 1.5;
        }

        .input-area {
            background: white;
            padding: 20px;
            border-top: 1px solid #e5e7eb;
        }

        .input-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            gap: 10px;
        }

        #userInput {
            flex: 1;
            padding: 15px 20px;
            border: 1px solid #d1d5db;
            border-radius: 10px;
            font-size: 16px;
            outline: none;
        }

        #userInput:focus {
            border-color: #f97316;
            box-shadow: 0 0 0 3px rgba(249, 115, 22, 0.1);
        }

        #sendBtn {
            background: #f97316;
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: background 0.3s;
        }

        #sendBtn:hover {
            background: #ea580c;
        }

        #sendBtn:active {
            transform: scale(0.98);
        }
    </style>
</head>
<body>
    <div class="header">
        <div class="header-icon">👨‍🍳</div>
        <div class="header-text">
            <h1>Asisten Resep Masakan</h1>
            <p>Tanyakan resep favoritmu!</p>
        </div>
    </div>

    <div class="chat-container" id="chatContainer">
        <div class="message bot">
            <div class="message-content">
                Halo! Saya asisten resep masakan. Saya bisa membantu Anda menemukan resep masakan Indonesia. Coba tanya saya tentang resep seperti "nasi goreng", "rendang", "soto ayam", atau tanyakan "apa saja resep yang tersedia?"
            </div>
        </div>
    </div>

    <div class="input-area">
        <div class="input-container">
            <input type="text" id="userInput" placeholder="Tanyakan resep masakan..." />
            <button id="sendBtn">
                <span>📤</span>
                <span>Kirim</span>
            </button>
        </div>
    </div>

    <script>
        const recipes = {
            'nasi goreng': {
                name: 'Nasi Goreng',
                time: '20 menit',
                servings: '2 porsi',
                ingredients: [
                    '2 piring nasi putih',
                    '2 butir telur',
                    '3 siung bawang putih',
                    '5 siung bawang merah',
                    '2 sdm kecap manis',
                    '1 sdt terasi',
                    'Garam dan merica secukupnya',
                    'Minyak untuk menumis'
                ],
                steps: [
                    'Haluskan bawang putih, bawang merah, dan terasi',
                    'Panaskan minyak, tumis bumbu halus hingga harum',
                    'Masukkan telur, orak-arik hingga setengah matang',
                    'Tambahkan nasi putih, aduk rata',
                    'Tuang kecap manis, garam, dan merica',
                    'Aduk hingga bumbu meresap dan nasi kering',
                    'Sajikan dengan kerupuk dan acar'
                ]
            },
            'rendang': {
                name: 'Rendang Daging',
                time: '3 jam',
                servings: '6 porsi',
                ingredients: [
                    '1 kg daging sapi',
                    '1 liter santan kelapa',
                    '10 siung bawang merah',
                    '6 siung bawang putih',
                    '5 cm jahe',
                    '3 cm lengkuas',
                    '5 cabai merah',
                    '2 batang serai',
                    '3 lembar daun jeruk',
                    'Garam dan gula secukupnya'
                ],
                steps: [
                    'Haluskan bawang merah, bawang putih, jahe, dan cabai',
                    'Potong daging menjadi kubus ukuran sedang',
                    'Tumis bumbu halus, lengkuas, serai, dan daun jeruk',
                    'Masukkan daging, aduk hingga berubah warna',
                    'Tuang santan, masak dengan api kecil',
                    'Masak sambil diaduk hingga santan menyusut dan berminyak',
                    'Lanjutkan memasak hingga daging empuk dan bumbu kering',
                    'Rendang siap disajikan'
                ]
            },
            'soto ayam': {
                name: 'Soto Ayam',
                time: '45 menit',
                servings: '4 porsi',
                ingredients: [
                    '500 gram ayam',
                    '2 liter air',
                    '5 siung bawang putih',
                    '6 siung bawang merah',
                    '3 cm kunyit',
                    '2 cm jahe',
                    '2 batang serai',
                    '3 lembar daun jeruk',
                    'Daun bawang dan seledri',
                    'Bihun, telur rebus, kol'
                ],
                steps: [
                    'Rebus ayam hingga matang, suwir-suwir',
                    'Haluskan bawang putih, bawang merah, kunyit, jahe',
                    'Tumis bumbu halus hingga harum',
                    'Masukkan bumbu tumis ke kuah kaldu ayam',
                    'Tambahkan serai dan daun jeruk',
                    'Masak hingga mendidih dan bumbu meresap',
                    'Siapkan mangkuk: bihun, suwiran ayam, telur, kol',
                    'Siram dengan kuah panas',
                    'Taburi daun bawang dan seledri'
                ]
            },
            'gado-gado': {
                name: 'Gado-Gado',
                time: '30 menit',
                servings: '4 porsi',
                ingredients: [
                    '100 gram kacang tanah goreng',
                    '3 siung bawang putih',
                    '2 cabai merah',
                    '2 sdm gula merah',
                    'Air asam jawa',
                    'Kol, kangkung, tauge',
                    'Kentang rebus',
                    'Telur rebus',
                    'Kerupuk'
                ],
                steps: [
                    'Rebus sayuran hingga matang',
                    'Haluskan kacang tanah, bawang putih, cabai',
                    'Tambahkan gula merah dan air asam jawa',
                    'Masak bumbu kacang hingga mengental',
                    'Tata sayuran dan pelengkap di piring',
                    'Siram dengan bumbu kacang',
                    'Sajikan dengan kerupuk'
                ]
            },
            'ayam goreng': {
                name: 'Ayam Goreng Kremes',
                time: '60 menit',
                servings: '4 porsi',
                ingredients: [
                    '1 kg ayam potong',
                    '5 siung bawang putih',
                    '3 cm kunyit',
                    '2 cm jahe',
                    '1 sdt ketumbar',
                    'Garam secukupnya',
                    'Air untuk merebus',
                    'Minyak untuk menggoreng',
                    'Tepung beras untuk kremesan'
                ],
                steps: [
                    'Haluskan bawang putih, kunyit, jahe, ketumbar',
                    'Lumuri ayam dengan bumbu halus dan garam',
                    'Diamkan 30 menit',
                    'Rebus ayam dengan sisa bumbu hingga empuk',
                    'Angkat dan tiriskan',
                    'Goreng ayam hingga kecokelatan',
                    'Goreng sisa kuah dengan tepung beras untuk kremesan',
                    'Sajikan ayam dengan kremesan di atasnya'
                ]
            }
        };

        const chatContainer = document.getElementById('chatContainer');
        const userInput = document.getElementById('userInput');
        const sendBtn = document.getElementById('sendBtn');

        function addMessage(type, content, recipe = null) {
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${type}`;
            
            const contentDiv = document.createElement('div');
            contentDiv.className = 'message-content';
            
            if (recipe) {
                contentDiv.innerHTML = `
                    <div class="recipe-card">
                        <div class="recipe-title">${recipe.name}</div>
                        <div class="recipe-meta">
                            <span>⏱️ ${recipe.time}</span>
                            <span>👥 ${recipe.servings}</span>
                        </div>
                        
                        <div class="recipe-section">
                            <h4>Bahan-bahan:</h4>
                            <ul>
                                ${recipe.ingredients.map(ing => `<li>${ing}</li>`).join('')}
                            </ul>
                        </div>
                        
                        <div class="recipe-section">
                            <h4>Cara Memasak:</h4>
                            <ol>
                                ${recipe.steps.map(step => `<li>${step}</li>`).join('')}
                            </ol>
                        </div>
                    </div>
                `;
            } else {
                contentDiv.textContent = content;
            }
            
            messageDiv.appendChild(contentDiv);
            chatContainer.appendChild(messageDiv);
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        function findRecipe(query) {
            const lowerQuery = query.toLowerCase();
            
            if (lowerQuery.includes('tersedia') || lowerQuery.includes('ada apa') || lowerQuery.includes('menu')) {
                const recipeList = Object.values(recipes).map((r, i) => `${i + 1}. ${r.name}`).join('\n');
                return {
                    type: 'list',
                    text: `Berikut resep yang tersedia:\n\n${recipeList}\n\nSilakan tanyakan resep yang Anda inginkan!`
                };
            }

            for (const [key, recipe] of Object.entries(recipes)) {
                if (lowerQuery.includes(key)) {
                    return { type: 'recipe', data: recipe };
                }
            }

            return null;
        }

        function handleSend() {
            const query = userInput.value.trim();
            if (!query) return;

            addMessage('user', query);
            userInput.value = '';

            setTimeout(() => {
                const result = findRecipe(query);
                
                if (result) {
                    if (result.type === 'recipe') {
                        addMessage('bot', '', result.data);
                    } else {
                        addMessage('bot', result.text);
                    }
                } else {
                    addMessage('bot', 'Maaf, saya belum memiliki resep tersebut. Coba tanyakan resep lain seperti: nasi goreng, rendang, soto ayam, gado-gado, atau ayam goreng.');
                }
            }, 500);
        }

        sendBtn.addEventListener('click', handleSend);
        userInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') handleSend();
        });
    </script>
</body>
</html>
