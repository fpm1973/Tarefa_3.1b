<template>
  <section class="page-section">
    <b-container>
      <HeaderPage title="Login" />

     <div class="container">
        <header>
            <h1>Expert (Especialista) *** Protótipo ***</h1>
        </header>

        <section class="main-content">
            <div class="form-fields">
                <form>
                    <div class="field-group">
                        <label for="nome">Nome do especialista.</label>
                        <input type="text" id="nome" name="nome" value="Fernando Monteiro" required>
                    </div>

                    <div class="field-group">
                        <label for="titulo">Título académico</label>
                        <select id="titulo" name="titulo" required>
                            <option value="investigador" selected>Investigador</option>
                            <option value="biologo">Biólogo</option>
                            <option value="veterinario">Veterinário</option>
                        </select>
                    </div>

                    <div class="field-group">
                        <label for="biografia">Biografia</label>
                        <textarea id="biografia" name="biografia" placeholder="1004166"></textarea>
                    </div>
                </form>
            </div>
            
            <aside class="photo-section">
                <div class="photo-placeholder">👤</div>
                <button>Foto</button>
            </aside>
        </section>

        <section class="speciality-selection">
            <div class="field-group">
                <label>Especialidade</label>
                <div class="speciality-buttons">
                    <button class="active" type="button">Aves</button>
                    <button type="button">Mamífero</button>
                    <button type="button">Répteis</button>
                    <button type="button">Peixe</button>
                    </div>
            </div>
        </section>
        
        <div class="validate-button">
            <button type="submit">Validar</button>
        </div>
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
.form-fields { flex: 2; }
.photo-section { flex: 1; text-align: center; }

/* Campos de Formulário */
.field-group { margin-bottom: 15px; }
label { display: block; margin-bottom: 5px; font-weight: bold; }
input[type="text"], select, textarea { 
    width: 100%; 
    padding: 8px; 
    border: 1px solid #ccc; 
    box-sizing: border-box; 
}
textarea { height: 150px; resize: vertical; }

/* Botões de Especialidade */
.speciality-buttons { 
    display: flex; 
    margin-top: 10px; 
    border: 1px solid #ccc; /* Simular o agrupamento */
}
.speciality-buttons button {
    flex-grow: 1; /* Distribui o espaço igualmente */
    padding: 10px 15px;
    border: none;
    cursor: pointer;
    background-color: #eee;
    color: #333;
    border-right: 1px solid #ccc;
}
.speciality-buttons button:last-child { border-right: none; }
.speciality-buttons button.active {
    background-color: #007bff; /* Azul forte - Botão 'Aves' */
    color: white;
    font-weight: bold;
}

/* Botão principal 'Validar' */
.validate-button {
    text-align: center;
    margin-top: 20px;
}
.validate-button button {
    padding: 10px 40px;
    background-color: #007bff; /* Azul */
    color: white;
    border: none;
    cursor: pointer;
    font-size: 1.1em;
    border-radius: 5px;
}

/* Foto e Placeholder */
.photo-placeholder {
    width: 100%;
    height: 150px;
    background-color: #eee;
    border: 1px solid #ccc;
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    /* Ícone de perfil genérico */
    font-size: 80px; 
    color: #aaa;
}

</style>
