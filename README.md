```html
</head>
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <title>Confirmação de Matrícula</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(to right, #6a11cb, #2575fc); /* Fundo colorido */
      font-family: 'Segoe UI', sans-serif;
      color: #333;
    }

    .container {
      background: #fff;
      max-width: 400px;
      margin: 60px auto;
      padding: 30px;
      border-radius: 12px;
      box-shadow: 0 0 20px rgba(0,0,0,0.2);
    }

    h2 {
      text-align: center;
      color: #2597fc;
    }

    input, select, button {
      width: 100%;
      padding: 12px;
      margin: 9px 0;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 12px;
    }

    button {
      background-color: #2575fc;
      color: purple;
      border: none;
      font-weight: bold;
      transition: 0.3s;
    }

    button:hover {
      background-color: #1a56c2;
    }

    label {
      font-weight: bold;
    }
  </style>
</head>
 
<body>

  <form onsubmit="enviarFormulario(); return false;">
  <h2>Matrícula Online</h2>
    <input type="text" placeholder="Nome completo" required>
    <input type="email" placeholder="Email" required>
    <input type="tel" placeholder="Telefone" required>
<input type = "text" id = "bi" placeholder = "Número do BI" required>
    <input type = "change_number" id = "date" placeholder = "Data de nascimento" required>
    <input type = "number" id = "grade" placeholder = "classe" required>
    <input type = "file" id = "certificado" placeholder = "Certificado do aluno" required>
      <enctype="multipart/form-data" required>
          </head>
  </body>
 <select id="curso" required>
      <option value="">Selecione o curso</option>
      <option value="Gestão de Sistemas Informáticos">Gestão de Sistemas Informáticos</option>
        <option value="Gestão Empresarial">Gestão Empresarial</option>
        <option value="Energia e Instalação Eléctrica">Energia e Instalação Eléctrica</option>
      </select>
          <button type="submit">Enviar</button>
                
            <script>  
           function enviarFormulário() {
             alert("Matrícula enviada com sucesso");
      // Aqui entraria o envio para servidor ou banco de dados
    }
    </script>
     <body>
    
     </form>
    < ! - - Campo de idade  - ->
        <label
        for="idade">Idade:</label><br>
            <input type = "number" id = "idade"
            name = "idade"><br><br>
    < ! - - Campo de gênero - ->
        <label
        for="genero">Gênero:</label><br>
            <select id = "genero" required>
            name = "genero">
                <option value = "masculino">Masculino</option>
          <option value = "feminino">Feminino</option><br><br>
    
   #FFFF2C00
       </script>
           </body>
    </html>
```
