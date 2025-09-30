<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Italian Vocabulary Game</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.2em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 10px;
        }

        .italian-flag {
            display: inline-block;
            width: 20px;
            height: 15px;
            background: linear-gradient(to right, #009246 33%, #FFFFFF 33%, #FFFFFF 66%, #CE2B37 66%);
            margin-right: 8px;
            border-radius: 2px;
            vertical-align: middle;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Italian Vocabulary Game</h1>
            <p>Learn and practice these Italian words!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Translations</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Italian Vocabulary</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>fiume</h3>
                    <p><strong>Translation:</strong> river</p>
                    <p><strong>Part of Speech:</strong> noun (masculine)</p>
                    <p class="example"><strong>Example:</strong> "Il fiume Po è il più lungo d'Italia." (The Po River is the longest in Italy.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>accogliente</h3>
                    <p><strong>Translation:</strong> cozy, welcoming</p>
                    <p><strong>Part of Speech:</strong> adjective</p>
                    <p class="example"><strong>Example:</strong> "Questa stanza è molto accogliente." (This room is very cozy.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>durato</h3>
                    <p><strong>Translation:</strong> lasted</p>
                    <p><strong>Part of Speech:</strong> verb (past participle)</p>
                    <p class="example"><strong>Example:</strong> "Il concerto è durato due ore." (The concert lasted two hours.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>alcune volte</h3>
                    <p><strong>Translation:</strong> sometimes, a few times</p>
                    <p><strong>Part of Speech:</strong> adverbial phrase</p>
                    <p class="example"><strong>Example:</strong> "Alcune volte vado al cinema." (Sometimes I go to the cinema.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>finestra</h3>
                    <p><strong>Translation:</strong> window</p>
                    <p><strong>Part of Speech:</strong> noun (feminine)</p>
                    <p class="example"><strong>Example:</strong> "Apri la finestra, per favore." (Open the window, please.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>brutto</h3>
                    <p><strong>Translation:</strong> ugly, bad</p>
                    <p><strong>Part of Speech:</strong> adjective</p>
                    <p class="example"><strong>Example:</strong> "Questo è un brutto film." (This is a bad movie.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>migliorare</h3>
                    <p><strong>Translation:</strong> to improve</p>
                    <p><strong>Part of Speech:</strong> verb</p>
                    <p class="example"><strong>Example:</strong> "Devo migliorare il mio italiano." (I need to improve my Italian.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>guidare</h3>
                    <p><strong>Translation:</strong> to drive</p>
                    <p><strong>Part of Speech:</strong> verb</p>
                    <p class="example"><strong>Example:</strong> "Mio fratello sa guidare." (My brother knows how to drive.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>stanco</h3>
                    <p><strong>Translation:</strong> tired</p>
                    <p><strong>Part of Speech:</strong> adjective</p>
                    <p class="example"><strong>Example:</strong> "Sono stanco dopo il lavoro." (I'm tired after work.)</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="italian-flag"></span>parole</h3>
                    <p><strong>Translation:</strong> words</p>
                    <p><strong>Part of Speech:</strong> noun (feminine plural)</p>
                    <p class="example"><strong>Example:</strong> "Non conosco queste parole." (I don't know these words.)</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">fiume</span>
                    <span class="word-option">accogliente</span>
                    <span class="word-option">durato</span>
                    <span class="word-option">alcune volte</span>
                    <span class="word-option">finestra</span>
                    <span class="word-option">brutto</span>
                    <span class="word-option">migliorare</span>
                    <span class="word-option">guidare</span>
                    <span class="word-option">stanco</span>
                    <span class="word-option">parole</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the Italian words with their English translations</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Italian Words</h4>
                    <div class="match-item" data-word="fiume" onclick="selectMatch(this)">fiume</div>
                    <div class="match-item" data-word="accogliente" onclick="selectMatch(this)">accogliente</div>
                    <div class="match-item" data-word="durato" onclick="selectMatch(this)">durato</div>
                    <div class="match-item" data-word="alcune volte" onclick="selectMatch(this)">alcune volte</div>
                    <div class="match-item" data-word="finestra" onclick="selectMatch(this)">finestra</div>
                    <div class="match-item" data-word="brutto" onclick="selectMatch(this)">brutto</div>
                    <div class="match-item" data-word="migliorare" onclick="selectMatch(this)">migliorare</div>
                    <div class="match-item" data-word="guidare" onclick="selectMatch(this)">guidare</div>
                    <div class="match-item" data-word="stanco" onclick="selectMatch(this)">stanco</div>
                    <div class="match-item" data-word="parole" onclick="selectMatch(this)">parole</div>
                </div>
                <div class="match-column">
                    <h4>English Translations</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: What does "fiume" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Mountain</div>
                    <div class="option" onclick="selectOption(this, true)">River</div>
                    <div class="option" onclick="selectOption(this, false)">Lake</div>
                    <div class="option" onclick="selectOption(this, false)">Ocean</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: If a room is "accogliente", it is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Very large</div>
                    <div class="option" onclick="selectOption(this, true)">Cozy and welcoming</div>
                    <div class="option" onclick="selectOption(this, false)">Very cold</div>
                    <div class="option" onclick="selectOption(this, false)">Empty</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: "Durato" is the past participle of a verb meaning:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To begin</div>
                    <div class="option" onclick="selectOption(this, true)">To last</div>
                    <div class="option" onclick="selectOption(this, false)">To sleep</div>
                    <div class="option" onclick="selectOption(this, false)">To eat</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: "Alcune volte" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Always</div>
                    <div class="option" onclick="selectOption(this, true)">Sometimes</div>
                    <div class="option" onclick="selectOption(this, false)">Never</div>
                    <div class="option" onclick="selectOption(this, false)">Often</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: What is the English translation of "finestra"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Door</div>
                    <div class="option" onclick="selectOption(this, true)">Window</div>
                    <div class="option" onclick="selectOption(this, false)">Wall</div>
                    <div class="option" onclick="selectOption(this, false)">Floor</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: "Brutto" can mean both "ugly" and:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Beautiful</div>
                    <div class="option" onclick="selectOption(this, true)">Bad</div>
                    <div class="option" onclick="selectOption(this, false)">Big</div>
                    <div class="option" onclick="selectOption(this, false)">Small</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: "Migliorare" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To make worse</div>
                    <div class="option" onclick="selectOption(this, true)">To improve</div>
                    <div class="option" onclick="selectOption(this, false)">To forget</div>
                    <div class="option" onclick="selectOption(this, false)">To remember</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: If you know how to "guidare", you can:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Cook a meal</div>
                    <div class="option" onclick="selectOption(this, true)">Drive a car</div>
                    <div class="option" onclick="selectOption(this, false)">Speak Italian</div>
                    <div class="option" onclick="selectOption(this, false)">Swim</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: "Stanco" describes how you feel when you:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Are hungry</div>
                    <div class="option" onclick="selectOption(this, true)">Are tired</div>
                    <div class="option" onclick="selectOption(this, false)">Are happy</div>
                    <div class="option" onclick="selectOption(this, false)">Are excited</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: "Parole" is the plural of "parola", which means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Sentence</div>
                    <div class="option" onclick="selectOption(this, true)">Word</div>
                    <div class="option" onclick="selectOption(this, false)">Letter</div>
                    <div class="option" onclick="selectOption(this, false)">Book</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "fiume", text: "River" },
            { meaning: "accogliente", text: "Cozy, welcoming" },
            { meaning: "durato", text: "Lasted" },
            { meaning: "alcune volte", text: "Sometimes, a few times" },
            { meaning: "finestra", text: "Window" },
            { meaning: "brutto", text: "Ugly, bad" },
            { meaning: "migliorare", text: "To improve" },
            { meaning: "guidare", text: "To drive" },
            { meaning: "stanco", text: "Tired" },
            { meaning: "parole", text: "Words" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "Il <input type='text' class='fill-blank' data-answer='fiume' placeholder='answer'> Po è il più lungo d'Italia.", answer: "fiume" },
            { text: "Questa stanza è molto <input type='text' class='fill-blank' data-answer='accogliente' placeholder='answer'>.", answer: "accogliente" },
            { text: "Il concerto è <input type='text' class='fill-blank' data-answer='durato' placeholder='answer'> due ore.", answer: "durato" },
            { text: "<input type='text' class='fill-blank' data-answer='Alcune volte' placeholder='answer'> vado al cinema.", answer: "Alcune volte" },
            { text: "Apri la <input type='text' class='fill-blank' data-answer='finestra' placeholder='answer'>, per favore.", answer: "finestra" },
            { text: "Questo è un <input type='text' class='fill-blank' data-answer='brutto' placeholder='answer'> film.", answer: "brutto" },
            { text: "Devo <input type='text' class='fill-blank' data-answer='migliorare' placeholder='answer'> il mio italiano.", answer: "migliorare" },
            { text: "Mio fratello sa <input type='text' class='fill-blank' data-answer='guidare' placeholder='answer'>.", answer: "guidare" },
            { text: "Sono <input type='text' class='fill-blank' data-answer='stanco' placeholder='answer'> dopo il lavoro.", answer: "stanco" },
            { text: "Non conosco queste <input type='text' class='fill-blank' data-answer='parole' placeholder='answer'>.", answer: "parole" },
            { text: "Il Tevere è un <input type='text' class='fill-blank' data-answer='fiume' placeholder='answer'> importante di Roma.", answer: "fiume" },
            { text: "Vorrei <input type='text' class='fill-blank' data-answer='migliorare' placeholder='answer'> la mia pronuncia.", answer: "migliorare" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
