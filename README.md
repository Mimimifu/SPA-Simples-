# Live Server para SPA Dinâmica

Vou criar um servidor simples em Node.js para você testar a aplicação localmente. Isso será útil principalmente para as requisições à API, já que alguns navegadores bloqueiam requisições CORS do `file://`.

## Estrutura completa do projeto:

### 1. **Estrutura de diretórios:**
```
spa-mutation-observer/
├── index.html
├── style.css
├── script.js
├── server.js
├── package.json
└── README.md
```

### 2. **index.html (completo):**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SPA Dinâmica com MutationObserver</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- Menu Fixo -->
    <header id="fixed-menu">
        <nav>
            <div class="menu-header">
                <h1><i class="fas fa-code"></i> SPA Dinâmica</h1>
                <button id="toggle-menu" class="mobile-toggle">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
            <ul id="menu-list"></ul>
            <div class="menu-stats">
                <span id="section-count">0 seções</span>
                <span id="tab-count">0 abas</span>
            </div>
        </nav>
    </header>

    <!-- Conteúdo Principal -->
    <main id="content">
        <!-- Seção Inicial -->
        <section id="home" class="active">
            <div class="hero">
                <h2><i class="fas fa-rocket"></i> SPA com MutationObserver</h2>
                <p>Esta aplicação demonstra uma Single Page Application com menu dinâmico, abas e persistência em LocalStorage.</p>
            </div>
            
            <div class="features">
                <div class="feature-card">
                    <i class="fas fa-sync-alt"></i>
                    <h3>Observer em Tempo Real</h3>
                    <p>Detecta alterações no DOM automaticamente</p>
                </div>
                <div class="feature-card">
                    <i class="fas fa-save"></i>
                    <h3>Persistência</h3>
                    <p>Salva estado automaticamente no LocalStorage</p>
                </div>
                <div class="feature-card">
                    <i class="fas fa-bolt"></i>
                    <h3>API Dinâmica</h3>
                    <p>Busca dados externos e cria abas automaticamente</p>
                </div>
            </div>
        </section>

        <!-- Seção de Controles -->
        <section id="controles">
            <h2><i class="fas fa-gamepad"></i> Controles</h2>
            <div class="controls-grid">
                <button class="control-btn" onclick="addNewSection()">
                    <i class="fas fa-plus-circle"></i> Nova Seção
                </button>
                <button class="control-btn" onclick="fetchData()">
                    <i class="fas fa-cloud-download-alt"></i> Buscar da API
                </button>
                <button class="control-btn" onclick="addRandomTab()">
                    <i class="fas fa-tab"></i> Nova Aba
                </button>
                <button class="control-btn" onclick="clearAll()">
                    <i class="fas fa-trash"></i> Limpar Tudo
                </button>
            </div>
            
            <div class="api-controls">
                <h3>Configuração da API</h3>
                <div class="input-group">
                    <label for="api-url">URL da API:</label>
                    <input type="text" id="api-url" 
                           value="https://jsonplaceholder.typicode.com/posts" 
                           placeholder="https://api.exemplo.com/dados">
                    <button onclick="fetchCustomAPI()">
                        <i class="fas fa-search"></i> Buscar
                    </button>
                </div>
            </div>
        </section>

        <!-- Seção de Demonstração -->
        <section id="demo">
            <h2><i class="fas fa-vial"></i> Demonstração</h2>
            <div class="demo-area">
                <p>Adicione elementos HTML abaixo para ver o MutationObserver em ação:</p>
                <div class="demo-controls">
                    <button onclick="addDemoElement('p', 'Parágrafo adicionado em ' + new Date().toLocaleTimeString())">
                        <i class="fas fa-paragraph"></i> + Parágrafo
                    </button>
                    <button onclick="addDemoElement('div', '<h4>Div Nova</h4><p>Conteúdo dinâmico</p>')">
                        <i class="fas fa-square"></i> + Div
                    </button>
                    <button onclick="addDemoElement('section', '<h3>Seção Nova</h3><p>ID: section-' + Date.now() + '</p>')">
                        <i class="fas fa-layer-group"></i> + Seção
                    </button>
                </div>
                <div id="demo-container" class="demo-container">
                    <!-- Elementos serão adicionados aqui -->
                </div>
            </div>
        </section>

        <!-- Container para Abas Dinâmicas -->
        <div id="tabs-container" class="tabs-container">
            <h2><i class="fas fa-folder-open"></i> Abas da API</h2>
            <div id="tabs-content"></div>
        </div>

        <!-- Seção de Status -->
        <section id="status">
            <h2><i class="fas fa-chart-bar"></i> Status do Sistema</h2>
            <div class="status-cards">
                <div class="status-card">
                    <h3>LocalStorage</h3>
                    <p id="storage-size">0 KB</p>
                    <small>Espaço utilizado</small>
                </div>
                <div class="status-card">
                    <h3>Observer</h3>
                    <p id="observer-status">Ativo</p>
                    <small>Estado do MutationObserver</small>
                </div>
                <div class="status-card">
                    <h3>DOM</h3>
                    <p id="dom-elements">0 elementos</p>
                    <small>Elementos monitorados</small>
                </div>
            </div>
        </section>
    </main>

    <!-- Modal para API Response -->
    <div id="api-modal" class="modal">
        <div class="modal-content">
            <span class="close-modal">&times;</span>
            <h2><i class="fas fa-code"></i> Resposta da API</h2>
            <pre id="api-response"></pre>
        </div>
    </div>

    <!-- Scripts -->
    <script src="script.js"></script>
</body>
</html>
```

### 3. **style.css:**

```css
/* Reset e Variáveis */
:root {
    --primary: #667eea;
    --secondary: #764ba2;
    --dark: #2d3748;
    --light: #f7fafc;
    --success: #48bb78;
    --warning: #ed8936;
    --danger: #f56565;
    --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    --radius: 10px;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
    color: var(--dark);
    line-height: 1.6;
    min-height: 100vh;
}

/* Menu Fixo */
#fixed-menu {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    z-index: 1000;
    box-shadow: var(--shadow);
    padding: 0 20px;
}

#fixed-menu nav {
    max-width: 1200px;
    margin: 0 auto;
}

.menu-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 0;
}

.menu-header h1 {
    color: white;
    font-size: 1.5rem;
    display: flex;
    align-items: center;
    gap: 10px;
}

.mobile-toggle {
    display: none;
    background: none;
    border: none;
    color: white;
    font-size: 1.5rem;
    cursor: pointer;
}

#menu-list {
    display: flex;
    list-style: none;
    gap: 5px;
    padding: 10px 0;
    flex-wrap: wrap;
}

#menu-list li {
    margin: 0;
}

#menu-list a {
    display: block;
    padding: 8px 16px;
    background: rgba(255, 255, 255, 0.1);
    color: white;
    text-decoration: none;
    border-radius: 20px;
    transition: all 0.3s ease;
    font-weight: 500;
    border: 2px solid transparent;
}

#menu-list a:hover {
    background: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
    border-color: rgba(255, 255, 255, 0.3);
}

#menu-list a.active {
    background: white;
    color: var(--primary);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}

.menu-stats {
    display: flex;
    gap: 20px;
    padding: 10px 0;
    color: rgba(255, 255, 255, 0.8);
    font-size: 0.9rem;
}

/* Conteúdo Principal */
#content {
    max-width: 1200px;
    margin: 180px auto 40px;
    padding: 0 20px;
}

section {
    background: white;
    border-radius: var(--radius);
    padding: 30px;
    margin-bottom: 30px;
    box-shadow: var(--shadow);
    animation: fadeIn 0.5s ease;
    display: none;
}

section.active {
    display: block;
}

.hero {
    text-align: center;
    padding: 40px 20px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
    border-radius: var(--radius);
    margin-bottom: 30px;
}

.hero h2 {
    font-size: 2.5rem;
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 15px;
}

.features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 30px;
}

.feature-card {
    background: white;
    padding: 25px;
    border-radius: var(--radius);
    text-align: center;
    box-shadow: var(--shadow);
    transition: transform 0.3s ease;
}

.feature-card:hover {
    transform: translateY(-5px);
}

.feature-card i {
    font-size: 2.5rem;
    color: var(--primary);
    margin-bottom: 15px;
}

/* Controles */
.controls-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
    margin: 25px 0;
}

.control-btn {
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
    border: none;
    padding: 15px;
    border-radius: var(--radius);
    cursor: pointer;
    font-size: 1rem;
    font-weight: 500;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
}

.control-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.api-controls {
    margin-top: 30px;
    padding: 25px;
    background: #f8f9fa;
    border-radius: var(--radius);
}

.input-group {
    display: flex;
    gap: 10px;
    align-items: center;
    margin-top: 15px;
    flex-wrap: wrap;
}

.input-group input {
    flex: 1;
    min-width: 200px;
    padding: 12px 15px;
    border: 2px solid #e2e8f0;
    border-radius: var(--radius);
    font-size: 1rem;
}

.input-group button {
    padding: 12px 25px;
    background: var(--success);
    color: white;
    border: none;
    border-radius: var(--radius);
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
}

/* Demonstração */
.demo-area {
    margin-top: 25px;
}

.demo-controls {
    display: flex;
    gap: 10px;
    margin: 20px 0;
    flex-wrap: wrap;
}

.demo-controls button {
    padding: 10px 15px;
    background: var(--primary);
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
}

.demo-container {
    min-height: 200px;
    border: 2px dashed #cbd5e0;
    border-radius: var(--radius);
    padding: 20px;
    margin-top: 20px;
    background: #f8fafc;
}

/* Abas */
.tabs-container {
    background: white;
    border-radius: var(--radius);
    padding: 30px;
    margin-bottom: 30px;
    box-shadow: var(--shadow);
}

.tab-content {
    display: none;
    padding: 25px;
    margin: 20px 0;
    background: #f8fafc;
    border-radius: var(--radius);
    border-left: 4px solid var(--primary);
}

.tab-content.active {
    display: block;
    animation: slideIn 0.3s ease;
}

/* Status */
.status-cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
    margin-top: 25px;
}

.status-card {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 25px;
    border-radius: var(--radius);
    text-align: center;
}

/* Modal */
.modal {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    z-index: 2000;
    align-items: center;
    justify-content: center;
}

.modal-content {
    background: white;
    padding: 30px;
    border-radius: var(--radius);
    max-width: 800px;
    width: 90%;
    max-height: 80vh;
    overflow: auto;
}

.close-modal {
    float: right;
    font-size: 28px;
    cursor: pointer;
    color: var(--danger);
}

#api-response {
    background: #1a202c;
    color: #68d391;
    padding: 20px;
    border-radius: 5px;
    overflow: auto;
    font-family: 'Courier New', monospace;
    font-size: 0.9rem;
    margin-top: 20px;
    max-height: 400px;
}

/* Animações */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateX(-20px);
    }
    to {
        opacity: 1;
        transform: translateX(0);
    }
}

/* Responsividade */
@media (max-width: 768px) {
    .menu-header {
        flex-direction: column;
        gap: 15px;
    }
    
    .mobile-toggle {
        display: block;
    }
    
    #menu-list {
        display: none;
        flex-direction: column;
        width: 100%;
    }
    
    #menu-list.show {
        display: flex;
    }
    
    #content {
        margin-top: 220px;
    }
    
    .hero h2 {
        font-size: 1.8rem;
        flex-direction: column;
    }
    
    .controls-grid {
        grid-template-columns: 1fr;
    }
    
    .input-group {
        flex-direction: column;
        align-items: stretch;
    }
    
    .input-group input,
    .input-group button {
        width: 100%;
    }
}
```

### 4. **script.js:**

```javascript
// Aplicação SPA com MutationObserver
class SPAMutationApp {
    constructor() {
        this.initializeApp();
    }

    initializeApp() {
        // Elementos DOM
        this.fixedMenu = document.getElementById('fixed-menu');
        this.menuList = document.getElementById('menu-list');
        this.content = document.getElementById('content');
        this.tabsContainer = document.getElementById('tabs-content');
        
        // Estado da aplicação
        this.state = {
            sections: [],
            tabs: [],
            activeSection: 'home',
            observerActive: true
        };

        // Inicialização
        this.initObserver();
        this.loadState();
        this.bindEvents();
        this.updateMenu();
        this.showSection('home');
        this.updateStats();
    }

    // Mutation Observer
    initObserver() {
        this.observer = new MutationObserver((mutations) => {
            if (this.state.observerActive) {
                this.handleMutations(mutations);
                this.updateMenu();
                this.updateStats();
                this.saveState();
            }
        });

        this.observer.observe(this.content, {
            childList: true,
            subtree: true,
            attributes: true,
            attributeFilter: ['id', 'class']
        });

        console.log('MutationObserver iniciado');
    }

    handleMutations(mutations) {
        mutations.forEach(mutation => {
            if (mutation.type === 'childList') {
                console.log('Alteração no DOM:', mutation.addedNodes.length, 'nós adicionados');
            }
        });
    }

    // Menu Dinâmico
    updateMenu() {
        // Limpa menu
        this.menuList.innerHTML = '';

        // Adiciona seções
        const sections = this.content.querySelectorAll('section[id]');
        sections.forEach(section => {
            this.addMenuItem(section.id, section.querySelector('h2')?.textContent || section.id);
        });

        // Adiciona abas
        const tabs = this.tabsContainer.querySelectorAll('.tab-content[id]');
        tabs.forEach(tab => {
            const title = tab.querySelector('h3')?.textContent || `Aba ${tab.id}`;
            this.addMenuItem(tab.id, title, true);
        });

        // Atualiza contadores
        this.updateSectionCount(sections.length);
        this.updateTabCount(tabs.length);
    }

    addMenuItem(targetId, text, isTab = false) {
        // Verifica se já existe
        if (this.menuList.querySelector(`a[href="#${targetId}"]`)) return;

        const li = document.createElement('li');
        const a = document.createElement('a');
        a.href = `#${targetId}`;
        a.textContent = text;
        a.title = text;
        a.dataset.target = targetId;
        a.dataset.type = isTab ? 'tab' : 'section';

        a.addEventListener('click', (e) => {
            e.preventDefault();
            if (isTab) {
                this.showTab(targetId);
            } else {
                this.showSection(targetId);
            }
            this.setActiveMenuItem(targetId);
        });

        li.appendChild(a);
        this.menuList.appendChild(li);
    }

    setActiveMenuItem(targetId) {
        this.menuList.querySelectorAll('a').forEach(a => {
            a.classList.toggle('active', a.dataset.target === targetId);
        });
    }

    // Navegação
    showSection(sectionId) {
        // Oculta todas as seções
        this.content.querySelectorAll('section').forEach(section => {
            section.classList.remove('active');
        });

        // Mostra seção selecionada
        const targetSection = document.getElementById(sectionId);
        if (targetSection) {
            targetSection.classList.add('active');
            this.state.activeSection = sectionId;
            this.scrollToElement(targetSection);
        }
    }

    showTab(tabId) {
        // Oculta todas as abas
        this.tabsContainer.querySelectorAll('.tab-content').forEach(tab => {
            tab.classList.remove('active');
        });

        // Mostra aba selecionada
        const targetTab = document.getElementById(tabId);
        if (targetTab) {
            targetTab.classList.add('active');
            this.scrollToElement(targetTab);
        }
    }

    scrollToElement(element) {
        const headerHeight = this.fixedMenu.offsetHeight;
        const elementPosition = element.getBoundingClientRect().top;
        const offsetPosition = elementPosition + window.pageYOffset - headerHeight - 20;

        window.scrollTo({
            top: offsetPosition,
            behavior: 'smooth'
        });
    }

    // API e Dados Dinâmicos
    async fetchData(url = 'https://jsonplaceholder.typicode.com/posts?_limit=5') {
        try {
            this.showLoading(true);
            const response = await fetch(url);
            
            if (!response.ok) throw new Error(`HTTP ${response.status}`);
            
            const data = await response.json();
            
            // Limpa abas existentes
            this.tabsContainer.innerHTML = '';
            
            // Cria novas abas
            data.forEach((item, index) => {
                this.createTab(item, index);
            });

            // Mostra resposta no modal (para debug)
            this.showAPIResponse(data);
            
            // Atualiza menu
            this.updateMenu();
            
            // Mostra primeira aba
            if (data.length > 0) {
                const firstTabId = `tab-${data[0].id}`;
                this.showTab(firstTabId);
            }

            this.showNotification('Dados carregados com sucesso!', 'success');
            
        } catch (error) {
            console.error('Erro na API:', error);
            this.showNotification(`Erro: ${error.message}`, 'error');
            this.createErrorTab(error.message);
        } finally {
            this.showLoading(false);
        }
    }

    createTab(data, index) {
        const tabId = `tab-${data.id || index}`;
        const tabContent = document.createElement('div');
        tabContent.id = tabId;
        tabContent.className = 'tab-content';
        tabContent.innerHTML = `
            <div class="tab-header">
                <h3>${data.title || `Item ${index + 1}`}</h3>
                <span class="tab-badge">#${data.id || index + 1}</span>
            </div>
            <p>${data.body || 'Conteúdo não disponível'}</p>
            <div class="tab-footer">
                <small>Criado em: ${new Date().toLocaleDateString()}</small>
                ${data.userId ? `<span class="user-badge">Usuário: ${data.userId}</span>` : ''}
            </div>
        `;

        this.tabsContainer.appendChild(tabContent);
    }

    createErrorTab(errorMessage) {
        const tabId = 'tab-error';
        const tabContent = document.createElement('div');
        tabContent.id = tabId;
        tabContent.className = 'tab-content active';
        tabContent.innerHTML = `
            <div class="error-tab">
                <i class="fas fa-exclamation-triangle"></i>
                <h3>Erro ao carregar dados</h3>
                <p>${errorMessage}</p>
                <button onclick="app.fetchData()">
                    <i class="fas fa-redo"></i> Tentar novamente
                </button>
            </div>
        `;
        
        this.tabsContainer.appendChild(tabContent);
        this.updateMenu();
    }

    // Funções de Utilidade
    addNewSection() {
        const sectionId = `section-${Date.now()}`;
        const section = document.createElement('section');
        section.id = sectionId;
        section.innerHTML = `
            <h2><i class="fas fa-star"></i> Nova Seção ${sectionId}</h2>
            <p>Esta seção foi criada dinamicamente em ${new Date().toLocaleString()}</p>
            <p>O MutationObserver detectou automaticamente esta alteração e atualizou o menu.</p>
        `;
        
        this.content.appendChild(section);
        this.showSection(sectionId);
        this.showNotification('Nova seção adicionada!', 'success');
    }

    addRandomTab() {
        const tabId = `random-tab-${Math.floor(Math.random() * 1000)}`;
        const tabContent = document.createElement('div');
        tabContent.id = tabId;
        tabContent.className = 'tab-content active';
        tabContent.innerHTML = `
            <h3>Aba Aleatória #${tabId.split('-')[2]}</h3>
            <p>Conteúdo gerado dinamicamente.</p>
            <p><strong>Timestamp:</strong> ${Date.now()}</p>
        `;
        
        this.tabsContainer.appendChild(tabContent);
        this.updateMenu();
        this.showTab(tabId);
        this.showNotification('Nova aba criada!', 'success');
    }

    addDemoElement(tag, content) {
        const demoContainer = document.getElementById('demo-container');
        const element = document.createElement(tag);
        element.innerHTML = content;
        element.className = 'demo-element';
        
        // Adiciona ID se for uma section
        if (tag === 'section') {
            element.id = `demo-${Date.now()}`;
        }
        
        demoContainer.appendChild(element);
        
        // Destaca o novo elemento
        element.style.animation = 'fadeIn 0.5s ease';
        setTimeout(() => {
            element.style.animation = '';
        }, 500);
    }

    // LocalStorage
    saveState() {
        const state = {
            html: this.content.innerHTML,
            activeSection: this.state.activeSection,
            timestamp: new Date().toISOString()
        };
        
        try {
            localStorage.setItem('spa-app-state', JSON.stringify(state));
            this.updateStorageSize();
        } catch (e) {
            console.warn('Não foi possível salvar no LocalStorage:', e);
        }
    }

    loadState() {
        try {
            const saved = localStorage.getItem('spa-app-state');
            if (saved) {
                const state = JSON.parse(saved);
                this.content.innerHTML = state.html;
                this.state.activeSection = state.activeSection || 'home';
                
                this.showNotification('Estado restaurado do LocalStorage', 'info');
                console.log('Estado carregado:', state.timestamp);
            }
        } catch (e) {
            console.warn('Erro ao carregar estado:', e);
        }
    }

    clearAll() {
        if (confirm('Tem certeza que deseja limpar tudo? Esta ação não pode ser desfeita.')) {
            // Limpa abas
            this.tabsContainer.innerHTML = '';
            
            // Remove todas as seções exceto as padrão
            const defaultSections = ['home', 'controles', 'demo', 'status'];
            this.content.querySelectorAll('section').forEach(section => {
                if (!defaultSections.includes(section.id)) {
                    section.remove();
                }
            });
            
            // Limpa demo container
            const demoContainer = document.getElementById('demo-container');
            if (demoContainer) demoContainer.innerHTML = '';
            
            // Limpa LocalStorage
            localStorage.clear();
            
            // Reseta para home
            this.showSection('home');
            this.updateMenu();
            this.showNotification('Tudo limpo com sucesso!', 'success');
        }
    }

    // UI Helpers
    updateStats() {
        // Conta elementos
        const sections = this.content.querySelectorAll('section').length;
        const tabs = this.tabsContainer.querySelectorAll('.tab-content').length;
        
        // Atualiza contadores
        this.updateSectionCount(sections);
        this.updateTabCount(tabs);
        this.updateStorageSize();
        this.updateDOMCount();
    }

    updateSectionCount(count) {
        const counter = document.getElementById('section-count');
        if (counter) {
            counter.textContent = `${count} seções`;
        }
    }

    updateTabCount(count) {
        const counter = document.getElementById('tab-count');
        if (counter) {
            counter.textContent = `${count} abas`;
        }
    }

    updateStorageSize() {
        const storageSize = encodeURIComponent(JSON.stringify(localStorage)).length;
        const display = document.getElementById('storage-size');
        if (display) {
            const kb = (storageSize / 1024).toFixed(2);
            display.textContent = `${kb} KB`;
        }
    }

    updateDOMCount() {
        const display = document.getElementById('dom-elements');
        if (display) {
            const count = document.getElementsByTagName('*').length;
            display.textContent = `${count} elementos`;
        }
    }

    showNotification(message, type = 'info') {
        // Cria notificação
        const notification = document.createElement('div');
        notification.className = `notification notification-${type}`;
        notification.innerHTML = `
            <i class="fas fa-${type === 'success' ? 'check-circle' : type === 'error' ? 'exclamation-circle' : 'info-circle'}"></i>
            <span>${message}</span>
        `;
        
        // Adiciona ao body
        document.body.appendChild(notification);
        
        // Anima entrada
        setTimeout(() => notification.style.opacity = '1', 10);
        
        // Remove após 3 segundos
        setTimeout(() => {
            notification.style.opacity = '0';
            setTimeout(() => notification.remove(), 300);
        }, 3000);
        
        // Estilos inline para notificação
        notification.style.cssText = `
            position: fixed;
            top: 20px;
            right: 20px;
            background: ${type === 'success' ? 'var(--success)' : type === 'error' ? 'var(--danger)' : 'var(--primary)'};
            color: white;
            padding: 15px 20px;
            border-radius: var(--radius);
            display: flex;
            align-items: center;
            gap: 10px;
            z-index: 3000;
            box-shadow: var(--shadow);
            opacity: 0;
            transition: opacity 0.3s ease;
        `;
    }

    showLoading(show) {
        if (show) {
            this.showNotification('Carregando dados da API...', 'info');
        }
    }

    showAPIResponse(data) {
        const modal = document.getElementById('api-modal');
        const response = document.getElementById('api-response');
        
        if (modal && response) {
            response.textContent = JSON.stringify(data, null, 2);
            modal.style.display = 'flex';
        }
    }

    // Event Listeners
    bindEvents() {
        // Toggle menu mobile
        const toggleBtn = document.getElementById('toggle-menu');
        if (toggleBtn) {
            toggleBtn.addEventListener('click', () => {
                this.menuList.classList.toggle('show');
            });
        }

        // Close modal
        const closeModal = document.querySelector('.close-modal');
        if (closeModal) {
            closeModal.addEventListener('click', () => {
                document.getElementById('api-modal').style.display = 'none';
            });
        }

        // Fetch custom API
        window.fetchCustomAPI = () => {
            const url = document.getElementById('api-url').value;
            if (url) {
                this.fetchData(url);
            }
        };

        // Close modal on outside click
        window.addEventListener('click', (e) => {
            const modal = document.getElementById('api-modal');
            if (e.target === modal) {
                modal.style.display = 'none';
            }
        });

        // Global functions
        window.addNewSection = () => this.addNewSection();
        window.addRandomTab = () => this.addRandomTab();
        window.clearAll = () => this.clearAll();
        window.fetchData = (url) => this.fetchData(url);
        window.addDemoElement = (tag, content) => this.addDemoElement(tag, content);
        window.app = this;
    }
}

// Inicializa a aplicação quando o DOM estiver carregado
document.addEventListener('DOMContentLoaded', () => {
    new SPAMutationApp();
    
    // Adiciona estilos para notificações
    const style = document.createElement('style');
    style.textContent = `
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 20px;
            border-radius: 10px;
            color: white;
            display: flex;
            align-items: center;
            gap: 10px;
            z-index: 3000;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        .notification-success { background: var(--success); }
        .notification-error { background: var(--danger); }
        .notification-info { background: var(--primary); }
        .demo-element {
            background: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 5px;
            border-left: 4px solid var(--primary);
        }
        .tab-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        .tab-badge, .user-badge {
            background: var(--primary);
            color: white;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
        }
        .tab-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 20px;
            padding-top: 15px;
            border-top: 1px solid #e2e8f0;
        }
        .error-tab {
            text-align: center;
            padding: 40px 20px;
        }
        .error-tab i {
            font-size: 3rem;
            color: var(--danger);
            margin-bottom: 20px;
        }
    `;
    document.head.appendChild(style);
});
```

### 5. **server.js (Servidor Node.js):**

```javascript
const http = require('http');
const fs = require('fs');
const path = require('path');

const PORT = 3000;
const MIME_TYPES = {
    '.html': 'text/html',
    '.css': 'text/css',
    '.js': 'application/javascript',
    '.json': 'application/json',
    '.png': 'image/png',
    '.jpg': 'image/jpeg',
    '.jpeg': 'image/jpeg',
    '.gif': 'image/gif',
    '.svg': 'image/svg+xml',
    '.ico': 'image/x-icon'
};

const server = http.createServer((req, res) => {
    console.log(`${new Date().toISOString()} - ${req.method} ${req.url}`);
    
    // Trata CORS
    res.setHeader('Access-Control-Allow-Origin', '*');
    res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS');
    res.setHeader('Access-Control-Allow-Headers', 'Content-Type');
    
    // Roteamento
    let filePath = '.' + req.url;
    if (filePath === './') {
        filePath = './index.html';
    }
    
    const extname = path.extname(filePath);
    const contentType = MIME_TYPES[extname] || 'application/octet-stream';
    
    fs.readFile(filePath, (error, content) => {
        if (error) {
            if (error.code === 'ENOENT') {
                // Página não encontrada
                res.writeHead(404);
                res.end('404 - Arquivo não encontrado');
            } else {
                // Erro do servidor
                res.writeHead(500);
                res.end(`500 - Erro interno do servidor: ${error.code}`);
            }
        } else {
            // Sucesso
            res.writeHead(200, { 'Content-Type': contentType });
            res.end(content, 'utf-8');
        }
    });
});

server.listen(PORT, () => {
    console.log(`
╔═══════════════════════════════════════════╗
║      Servidor SPA MutationObserver        ║
╠═══════════════════════════════════════════╣
║  Servidor rodando em:                    ║
║  http://localhost:${PORT}                    ║
║                                           ║
║  Endpoints disponíveis:                  ║
║  • /          - Aplicação principal      ║
║  • /index.html - Aplicação principal      ║
║  • /style.css  - Estilos                 ║
║  • /script.js  - Script principal        ║
║                                           ║
║  Pressione Ctrl+C para encerrar           ║
╚═══════════════════════════════════════════╝
`);
    
    // Abre o navegador automaticamente (opcional)
    const { exec } = require('child_process');
    const platform = process.platform;
    
    let command;
    if (platform === 'win32') {
        command = `start http://localhost:${PORT}`;
    } else if (platform === 'darwin') {
        command = `open http://localhost:${PORT}`;
    } else {
        command = `xdg-open http://localhost:${PORT}`;
    }
    
    exec(command);
});

// Trata encerramento gracioso
process.on('SIGINT', () => {
    console.log('\n\nEncerrando servidor...');
    server.close(() => {
        console.log('Servidor encerrado.');
        process.exit(0);
    });
});
```

### 6. **package.json:**

```json
{
  "name": "spa-mutation-observer",
  "version": "1.0.0",
  "description": "SPA dinâmica com MutationObserver e LocalStorage",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "keywords": [
    "spa",
    "mutationobserver",
    "localstorage",
    "api",
    "vanilla-js"
  ],
  "author": "Seu Nome",
  "license": "MIT",
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### 7. **README.md:**

```markdown
# SPA Dinâmica com MutationObserver

Uma Single Page Application demonstrando o uso de MutationObserver para criar menus dinâmicos, abas e persistência de estado.

## Funcionalidades

✅ **SPA Completa** - Navegação sem recarregamento de página  
✅ **MutationObserver** - Detecta alterações no DOM em tempo real  
✅ **Menu Dinâmico** - Criado automaticamente baseado no conteúdo  
✅ **Persistência** - Salva estado no LocalStorage  
✅ **API Integrada** - Busca dados de API externa  
✅ **Responsivo** - Layout adaptado para mobile  
✅ **Notificações** - Feedback visual para o usuário  

## Como Executar

### Opção 1: Servidor Local (Recomendado)

```bash
# Clone o repositório
git clone [url-do-repositorio]

# Navegue até a pasta
cd spa-mutation-observer

# Instale as dependências
npm install

# Execute o servidor
npm start
```

O servidor iniciará em `http://localhost:3000` e abrirá automaticamente no seu navegador.

### Opção 2: Executar Direto

Simplesmente abra o arquivo `index.html` em seu navegador (algumas funcionalidades de API podem não funcionar devido a CORS).

## Funcionalidades da Aplicação

### 🎯 Controles Principais
- **Nova Seção**: Adiciona seções dinâmicas
- **Buscar da API**: Carrega dados da JSONPlaceholder
- **Nova Aba**: Cria abas com conteúdo aleatório
- **Limpar Tudo**: Remove conteúdo personalizado

### 🔍 Observador de Mutação
O MutationObserver monitora:
- Adição/remoção de elementos
- Alterações em atributos (id, class)
- Modificações no conteúdo

### 💾 Persistência
- Salva automaticamente no LocalStorage
- Restaura estado ao recarregar
- Mostra uso de armazenamento

### 📱 Responsivo
- Menu adaptável para mobile
- Layout flexível
- Animações suaves

## Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização moderna com variáveis e grid
- **JavaScript (ES6+)** - Lógica da aplicação
- **MutationObserver API** - Monitoramento DOM
- **Fetch API** - Requisições HTTP
- **LocalStorage API** - Persistência de dados
- **Node.js** - Servidor de desenvolvimento

## Estrutura do Projeto

```
spa-mutation-observer/
├── index.html          # Estrutura principal
├── style.css          # Estilos da aplicação
├── script.js          # Lógica JavaScript
├── server.js          # Servidor Node.js
├── package.json       # Dependências do projeto
└── README.md          # Documentação
```

## APIs de Exemplo

A aplicação usa por padrão:
- `https://jsonplaceholder.typicode.com/posts` - Posts de exemplo
- `https://jsonplaceholder.typicode.com/todos` - Tarefas
- `https://jsonplaceholder.typicode.com/users` - Usuários

Você pode modificar a URL no campo de entrada para testar outras APIs.

## Licença

MIT
```

## Instruções para Executar:

1. **Salve todos os arquivos** na mesma pasta:
   - `index.html`
   - `style.css`
   - `script.js`
   - `server.js`
   - `package.json`
   - `README.md` (opcional)

2. **Instale o Node.js** (se ainda não tiver):
   - Baixe em: https://nodejs.org/

3. **Abra o terminal** na pasta do projeto:

```bash
npm install
npm start
```

4. **Acesse no navegador:**
   - http://localhost:3000

## Funcionalidades Demonstráveis:

1. **Menu Dinâmico**: Adicione novas seções para ver o menu atualizar automaticamente
2. **MutationObserver**: Adicione elementos na área de demonstração
3. **API Integration**: Clique em "Buscar da API" para carregar dados externos
4. **LocalStorage**: Recarregue a página para ver o estado restaurado
5. **Abas Dinâmicas**: Crie novas abas com conteúdo aleatório
6. **Responsivo**: Reduza a janela para ver o menu mobile

O servidor inclui:
- ✅ CORS habilitado para APIs
- ✅ Auto-abertura no navegador
- ✅ Logs de acesso
- ✅ Encerramento gracioso

A aplicação está completa e pronta para demonstração!
