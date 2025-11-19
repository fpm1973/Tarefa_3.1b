<template>
  <section class="page-section">
    <b-container>
      <HeaderPage title="Login" />

     <div class="container">
        <header>
            <h1>Sponsor (Patrocinador) *** Protótipo ***</h1>
        </header>

        <form>
            <section class="main-content">
                <div class="form-fields-left">
                    <div class="field-group">
                        <label for="nome-empresa">Nome da empresa</label>
                        <div class="input-control">
                            <input type="text" id="nome-empresa" name="nome-empresa" value="empresa xpto" required>
                        </div>
                    </div>

                    <div class="field-group">
                        <label for="url">URL</label>
                        <div class="input-control">
                            <input type="text" id="url" name="url" value="www.empresaxpto.com" required>
                        </div>
                    </div>

                    <div class="field-group">
                        <label for="nivel">Nível de patrocínio</label>
                        <div class="input-control">
                            <select id="nivel" name="nivel" required>
                                <option value="medio" selected>Médio</option>
                                <option value="basico">Básico</option>
                                <option value="premium">Premium</option>
                            </select>
                        </div>
                    </div>
                </div>
                
                <aside class="logo-section">
                    <div class="logo-placeholder">🖼️</div>
                    <button type="button">Fazer Upload</button>
                </aside>
            </section>

            <section class="category-info-section">
                <div class="field-group">
                    <label>Categoria patrocínio</label>
                    <div class="input-control category-tabs">
                        <button class="active" type="button">Aves</button>
                        <button type="button">Mamífero</button>
                        <button type="button">Répteis</button>
                        <button type="button">Peixe</button>
                    </div>
                </div>

                <div class="field-group" style="align-items: flex-start;">
                    <label for="informacoes">Informações</label>
                    <div class="input-control">
                        <textarea id="informacoes" name="informacoes"></textarea>
                    </div>
                </div>
            </section>
            
            <div class="active-toggle">
                <label>Activo</label>
                <div class="toggle-buttons">
                    <button class="active-sim" type="button">Sim</button>
                    <button type="button">Não</button>
                </div>
            </div>

            <div class="validate-button">
                <button type="submit">Validar</button>
            </div>
        </form>
    </div>

 
    </b-container>
  </section>
</template>

<style scoped>

/* CSS Básico para simular o layout e o Mockup */
body { font-family: Arial, sans-serif; background-color: #f4f4f4; margin: 20px; }
.container { 
    background-color: white; 
    border: 1px solid #ccc; 
    padding: 20px; 
    max-width: 800px; 
    margin: auto; 
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}
header h1 { margin-top: 0; font-size: 1.2em; }

/* Layout principal (2 colunas) */
.main-content { display: flex; gap: 20px; }
.form-fields-left { flex: 2; }
.logo-section { flex: 1; text-align: center; }

/* Campos de Formulário */
.field-group { 
    display: flex; 
    align-items: center; 
    margin-bottom: 15px; 
}
.field-group label { 
    width: 150px; 
    font-weight: bold; 
}
.field-group .input-control { flex-grow: 1; }

input[type="text"], select, textarea { 
    width: 100%; 
    padding: 8px; 
    border: 1px solid #ccc; 
    box-sizing: border-box; 
}
textarea { height: 100px; resize: vertical; }

/* Estilo da área de Categoria/Informações */
.category-info-section { margin-top: 20px; }

/* Botões de Categoria (Tabs) */
.category-tabs { 
    display: flex; 
    margin-top: 5px; 
    border: 1px solid #ccc; 
}
.category-tabs button {
    flex-grow: 1; 
    padding: 10px 15px;
    border: none;
    cursor: pointer;
    background-color: #eee;
    color: #333;
    border-right: 1px solid #ccc;
}
.category-tabs button:last-child { border-right: none; }
.category-tabs button.active {
    background-color: #007bff; /* Azul forte - 'Aves' */
    color: white;
    font-weight: bold;
}

/* Botões de Status (Activo Sim/Não) */
.active-toggle {
    display: flex;
    align-items: center;
    margin-top: 20px;
    margin-bottom: 20px;
}
.active-toggle label { width: 150px; }
.toggle-buttons button {
    padding: 8px 20px;
    border: 1px solid #ccc;
    cursor: pointer;
    background-color: #eee;
}
.toggle-buttons button.active-sim {
    background-color: #007bff; 
    color: white;
    border-color: #007bff;
}

/* Botão principal 'Validar' */
.validate-button { text-align: center; }
.validate-button button {
    padding: 10px 40px;
    background-color: #007bff; 
    color: white;
    border: none;
    cursor: pointer;
    font-size: 1.1em;
    border-radius: 5px;
}

/* Placeholder do Logotipo */
.logo-placeholder {
    width: 100%;
    height: 150px;
    background-color: #eee;
    border: 1px solid #ccc;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 10px;
    /* Simular o X no placeholder */
    font-size: 50px; 
    color: #aaa;
}
</style>
