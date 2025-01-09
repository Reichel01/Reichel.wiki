<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lista de Regalos</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      padding: 0;
      background-color: #f9f9f9;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    .gift-list {
      max-width: 600px;
      margin: 0 auto;
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    }
    .gift-list input {
      width: calc(100% - 50px);
      padding: 10px;
      margin-bottom: 10px;
      border: 1px solid #ddd;
      border-radius: 4px;
    }
    .gift-list button {
      padding: 10px 20px;
      background-color: #28a745;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }
    .gift-list button:hover {
      background-color: #218838;
    }
    ul {
      list-style: none;
      padding: 0;
    }
    ul li {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 12px;
      border: 1px solid #ddd;
      border-radius: 4px;
      margin-bottom: 5px;
      background: #fafafa;
    }
    ul li span {
      flex-grow: 1;
    }
    .delete-btn {
      background-color: #dc3545;
      color: white;
      border: none;
      padding: 5px 10px;
      border-radius: 4px;
      cursor: pointer;
    }
    .delete-btn:hover {
      background-color: #c82333;
    }
  </style>
</head>
<body>
  <h1>Lista de Regalos</h1>
  <div class="gift-list">
    <input type="text" id="giftName" placeholder="Nombre del regalo">
    <input type="number" id="giftQuantity" placeholder="Cantidad" min="1" value="1">
    <button onclick="addGift()">Agregar Regalo</button>
    <ul id="gifts"></ul>
  </div>

  <script>
    function addGift() {
      const giftNameInput = document.getElementById('giftName');
      const giftQuantityInput = document.getElementById('giftQuantity');
      const giftName = giftNameInput.value.trim();
      const giftQuantity = parseInt(giftQuantityInput.value, 10);

      if (giftName === '' || isNaN(giftQuantity) || giftQuantity < 1) {
        alert('Por favor, introduce un nombre válido y una cantidad mayor a 0.');
        return;
      }

      const giftsList = document.getElementById('gifts');

      const listItem = document.createElement('li');
      const giftText = document.createElement('span');
      giftText.textContent = `${giftName} (x${giftQuantity})`;

      const deleteButton = document.createElement('button');
      deleteButton.textContent = 'Eliminar';
      deleteButton.className = 'delete-btn';
      deleteButton.onclick = function() {
        giftsList.removeChild(listItem);
      };

      listItem.appendChild(giftText);
      listItem.appendChild(deleteButton);
      giftsList.appendChild(listItem);

      giftNameInput.value = '';
      giftQuantityInput.value = 1;
    }
  </script>
</body>
</html>