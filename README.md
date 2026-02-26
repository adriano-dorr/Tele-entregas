# Tele-entregas
web que facilita a interação entre comercio e motoboy
const form = document.getElementById("pedidoForm");
const lista = document.getElementById("listaPedidos");
const totalSpan = document.getElementById("total");

let total = 0;

// NÚMERO DO WHATSAPP QUE RECEBERÁ OS PEDIDOS
const numeroWhatsApp = "numero de telefone do motoboy"; // coloque seu número aqui (com DDI + DDD)

form.addEventListener("submit", function(event) {
    event.preventDefault();

    const nome = document.getElementById("nome").value;
    const telefone = document.getElementById("telefone").value;
    const endereco = document.getElementById("endereco").value;
    const pagamento = document.getElementById("pagamento").value;
    const valor = parseFloat(document.getElementById("valor").value);

    const mensagem = `
 *NOVO PEDIDO*
 Cliente: ${nome}
 Telefone: ${telefone}
 Endereço: ${endereco}
 Pagamento: ${pagamento}
 Valor: R$ ${valor.toFixed(2)}
    `;

    const mensagemURL = encodeURIComponent(mensagem);
    const linkWhatsApp = `https://wa.me/${numeroWhatsApp}?text=${mensagemURL}`;

    const linha = document.createElement("tr");

    linha.innerHTML = `
        <td>${nome}</td>
        <td>${telefone}</td>
        <td>${endereco}</td>
        <td>${pagamento}</td>
        <td>R$ ${valor.toFixed(2)}</td>
        <td>
            <a href="${linkWhatsApp}" target="_blank">
                 Enviar
            </a>
        </td>
    `;

    lista.appendChild(linha);

    total += valor;
    totalSpan.textContent = total.toFixed(2);

    form.reset();
});

