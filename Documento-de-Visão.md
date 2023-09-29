# 1. Introdução
## 1.1 Propósito

Este documento tem como objetivo entregar um software de vendas de aparelhos eletrônicos chamado Unboxing.
## 1.2 Escopo
Este projeto tem como finalidade proporcionar aos usuários a compra e venda de produtos eletrônicos, tanto como, usados como produtos novos.
A equipe busca uma solução em software para fornecer um sistema de compra e venda de produtos, sendo que, deve possuir como características fundamentais a confiabilidade.
O software, a ser implementado, deve fazer cadastro de produtos, cadastro de usuários, cadastro de dados pessoais, rastreamento dos produtos comprados, favoritos, navegação drawer, carrinho de compras, categorias, histórico de compras, visualizar loja, histórico de visualização, configurações, dados pessoais, alterar senha, notificações, excluir conta, sair da conta.

## 1.3 Visão geral
Este documento descreve os detalhes sobre as características do software Unboxing a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.

# 2. Posição
## 2.1 Oportunidade de Negócios
A forma como se dá a oportunidade da  venda de produtos eletrônicos usados ou novos, e a baixa visibilidade para esse nicho específico, a falta de uma aplicação nessa área de produtos eletrônicos é de grande importância, assim, podendo gerar uma renda alternativa para o usuário e proporcionar a compra de um produto para os mesmos.
Nosso projeto visa solucionar este problema por meio da informatização do sistema de compra e venda de produtos eletrônicos usados ou novos.

| O problema seria | A dificuldade na compra e venda de produtos eletrônicos |
| -- | -- |
| que afeta | Pessoas que buscam comprar e vender algum desses produtos |
| cujo impacto é | A dificuldade na compra e venda desses produtos |
| e uma boa solução seria | Um sistema para a compra e venda desses produtos eletrônicos. |

## 2.2 Descrição dos casos de Uso
| Casos de uso | Descrição |
| --- | --- |
| UC01 - Favoritar Produtos | Favoritar um ou vários produtos para comprar depois |
| UC02 - Hístorico de produtos | Vê os produtos que foram visualizados e comprados |
| UC03 - Dados pessoais | Consultar/ editar os meus dados pessoais |
| UC04 - Loja | Anunciar, vender produtos usados ou novos e visualizar os produtos que foram vendidos |
| UC05 - Perfil | Visualizar e editar os dados, imagem do perfil |
| UC06 - Configurações | Configurar em geral o software |

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-12af4c9c-7fff-e740-07f9-a9366968007e"><h2 dir="ltr" style="line-height:1.2;margin-top:10pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:apple;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">2.3 Instrução de posição do produto</span></h2><div dir="ltr" style="margin-left:-1.4pt;" align="left">

Para | o corpo docente e responsáveis
-- | --
que | necessitam de uma ferramenta para a venda de produtos eletrônicos
o(a) | Unboxing é uma aplicação multiplataforma
que | Irá fazer a intermediação da compra e venda dos produtos
diferente do | método usado por outras plataformas, o nosso sistema não apresentará dificuldades de comunicação entre o cliente e vendedor e a dificuldade na compra e venda dos produtos.
nosso produto | É uma ótima alternativa funcional para o problema existente.

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3be1c9c2-7fff-3e7e-86d4-f4b54fa627d2"><h1 dir="ltr" style="line-height:1.2;margin-top:12pt;margin-bottom:6pt;"><span style="font-size:22pt;font-family:apple;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3 Descrições da parte interessada e do usuário</span></h1><h2 dir="ltr" style="line-height:1.2;margin-top:10pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:apple;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.1 Resumo da parte interessada</span></h2><div dir="ltr" style="margin-left:-1.4pt;" align="left">

Nome | Descrição | Responsabilidade
-- | -- | --
Equipe de desenvolvimento | Estudantes do Instituto Federal do Piauí(IFPI). | Desenvolver e Implementar o software.
Equipe de Gestão de Projeto | Estudantes do Instituto Federal do Piauí(IFPI). | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções.
Clientes | Estudantes do Instituto Federal do Piauí(IFPI). | Disponibilizar informações sobre o nicho de produtos eletrônicos .

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7885e933-7fff-be98-32ae-4cb9e4139db7"><h2 dir="ltr" style="line-height:1.2;text-align: justify;margin-top:10pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:apple;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">3.2 Principais necessidades da parte interessada</span></h2><br /><div dir="ltr" style="margin-left:-6.35pt;" align="left">

Necessidade | Prioridade | Interesses | Solução atual | Solução proposta
-- | -- | -- | -- | --
Vender produtos eletrônicos | Alta | Manter o controle das vendas feitas, e  facilitar a compra e venda para o usuário, de uma forma intuitiva. | Método prático e fácil para a compra e venda de produtos eletrônicos, onde os usuários poderão procurar esses produtos específicos. | Exercer uma gerência mais eficiente da compra e venda com o auxílio de um software com uma maior confiabilidade.
Notificar os usuários(cliente/vendedor). | Alta | Informar os vendedores e clientes sobre o pedido, tanto dos produtos vendidos como os entregues e não entregues. | Os vendedores receberão uma notificação sobre o produto entregue e os produtos não entregues, e também os produtos devolvidos. | Os clientes receberão uma notificação informando a compra efetuada do produto e o código de rastreio.

</div></b><!--EndFragment-->
</body>
</html>

# 4 Visão geral do produto
## 4.1 Perspectiva do Produto
O sistema irá oferecer uma maneira informatizada e eficiente de compra e venda para os usuários. O sistema irá permitir que o usuário compre ou venda seus produtos, dessa forma os usuários poderão escolher como trabalharão no aplicativo. Cada usuário terá acesso às compras e vendas no sistema, seus lucros e desempenho de vendas. A aplicação também fornecerá informações como: penalidades cometidas, produtos não enviados e produtos enviados e os entregues.