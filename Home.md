<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      font-family: arial, sans-serif;
      border-collapse: collapse;
      width: 100%;
  }

  td, th, h3 {
      border: 1px solid #dddddd;
      text-align: center;
      padding: 8px;
  }

  tr:nth-child(even) {
      background-color: #dddddd;
  }
  
  </style>

<title>Compre Celular</title>
</head>
<body>

	<div style="background-color:#696969;color:white;padding:20px;">
  <h2>Compre Celular</h2>
  <t1>Ola! Escolha o celular que melhor corresponde a sua realidade e realize a compra! </t1>
  </div>

<form action="action_page.php" method="post">
  <fieldset>
  Nome:<br>
  <input type="text" name="username"><br>
  Senha:<br>
  <input type="password" name="psw">
  <input type="submit" value="Entrar">
  </fieldset>
</form>

<div>
  <table>
      <tr>
        <td><img src="https://image.freepik.com/icones-gratis/equilbrio-smbolo-escala-libra_318-62801.png" alt="HTML5 Icon" width="128" height="128"></td>
        <td><img src="https://d2yd0u3irqwx65.cloudfront.net/img/2015/02/produto/8783/19/home/samsung-galaxy-win-2-branco.jpg" alt="HTML5 Icon" width="228" height="228"></td>
        <td><img src="https://d2yd0u3irqwx65.cloudfront.net/img/2016/04/produto/29682/19/home/smartphone-apple-iphone-6s-plus-64gb-cinza.jpg" alt="HTML5 Icon" width="228" height="228"></td>
      </tr>
    <tr>
      <th>Especificacao</th>
      <th>Samsumg Galaxy Win 2 Duos</th>
      <th>IPhone 6S Plus</th>
    </tr>
    <tr>
      <td>Preco</td>
      <td>R$652,49</td>
      <td>R$3.909,15</td>
    </tr>
    <tr>
      <td>Sistema Operacional</td>
      <td>Android</td>
      <td>IOS</td>
    </tr>
    <tr>
      <td>Tela</td>
      <td>4.5"</td>
      <td>5.5"</td>
    </tr>
    <tr>
      <td>Memoria Interna</td>
      <td>8 GB</td>
      <td>64 GB</td>
    </tr>
    <tr>
      <td>Memoria RAM</td>
      <td>1 GB</td>
      <td>2 GB</td>
    </tr>
    <tr>
      <td>Camera</td>
      <td>5 Megapixels</td>
      <td>12 Megapixels </td>
    </tr>
    <tr>
      <td>Camera Frontal</td>
      <td>2 Megapixels</td>
      <td>5 Megapixels</td>
    </tr>
      <tr>
      <th>Selecione sua escolha:</th>
      <th><input type="radio" name="gender" value="samsung">Comprar Samsumg Galaxy Win 2 Duos</th>
      <th><input type="radio" name="gender" value="iphone">Comprar IPhone 6S Plus</th>
    </tr>
  </table>

<h3>Finalize sua compra!</h3>
  <table>
    <tr>
      <td>
        <form action="action_page.php" method="post">
          Nome que esta no cartao:<br>
          <input type="text" name="name"><br><br>
          Numero do cartao:<br>
          <input type="integer" name="number"><br><br>
          Data de vencimento:<br>
          <input type="date" name="date"><br><br>
          Numero verificador:<br>
          <input type="integer" name="num"><br><br>
          <input type="submit" value="Finalizar Compra!"><br><br>
        </form>
      </td>
    </tr>
  </table>
</div>

</body>
</html>