<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <title>HubLab Agency</title>
  <style>
    /* Todos os estilos conforme últimos envios (estilos para cada seção: home, sobre, serviços, casting, cases, parceiros, contato), responsivo incluído */
    html, body {
      margin: 0;
      padding: 0;
      width: 100vw;
      min-height: 100vh;
      font-family: 'Helvetica Neue', Arial, sans-serif;
      background: #f5f8fa;
      overflow-x: hidden;
    }
    .video-bg {
      position: fixed;
      top: 0; left: 0;
      width: 100vw;
      height: 100vh;
      object-fit: cover;
      z-index: 0;
    }
    .overlay {
      position: fixed;
      top: 0; left: 0;
      width: 100vw;
      height: 100vh;
      background: rgba(0,0,0,0.20);
      z-index: 1;
      pointer-events: none;
    }
    .content {
      position: relative;
      z-index: 2;
      color: #fff;
      text-shadow: 1px 1px 5px #000;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding-left: 8vw;
    }
    .title {
      font-size: 4vw;
      font-weight: bold;
      letter-spacing: 1px;
      margin-bottom: 1vw;
    }
    .subtitle {
      font-size: 1.3vw;
      font-weight: 500;
      margin-bottom: 2vw;
    }
    .section {
      background: #f5f8fa;
      padding: 60px 7vw;
      display: flex;
      gap: 48px;
      align-items: start;
      min-height: 540px;
    }
    .section .text-box {
      flex: 1;
      max-width: 480px;
      color: #232323;
    }
    .section h2 {
      font-size: 2.5vw;
      font-weight: bold;
      margin-bottom: 24px;
      color: #232323;
    }
    .section .section-title {
      font-size: 2vw;
      font-weight: bold;
      margin-top: 12px;
      margin-bottom: 12px;
    }
    .section p {
      font-size: 1vw;
      margin-bottom: 16px;
      color: #222;
      line-height: 1.6;
    }
    .section ul {
      margin: 8px 0 16px 16px;
      font-size: 1vw;
      color: #222;
      padding-left: 16px;
    }
    .section video {
      flex: 1;
      max-width: 480px;
      min-width: 320px;
      border-radius: 20px;
      background: #eee;
      object-fit: cover;
      box-shadow: 0 8px 28px rgba(50,50,50,.09);
      margin-left: 10px;
    }
    .servicos-section {
      background: #212121;
      color: #fff;
      display: flex;
      gap: 40px;
      padding: 60px 7vw;
      min-height: 420px;
      align-items: center;
    }
    .servicos-logo-area {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .servicos-logo-area img {
      max-width: 340px;
      border-radius: 18px;
      box-shadow: 0 4px 22px rgba(0,0,0,.13);
      background:#f5f8fa;
    }
    .servicos-list-area {
      flex: 2;
      display: flex;
      flex-direction: column;
      justify-content: start;
    }
    .servicos-list-area h2 {
      font-size: 2vw;
      font-weight: bold;
      margin-bottom: 24px;
      letter-spacing: 2px;
    }
    .servico-bloco {
      margin-bottom: 18px;
    }
    .servico-titulo {
      font-weight: bold;
      font-size: 1.11vw;
      margin-bottom: 5px;
      letter-spacing: 1px;
    }
    .servico-texto {
      font-size: 1vw;
      line-height: 1.6;
      color: #e0e0e0;
      margin-bottom: 10px;
    }
    hr {
      border: none;
      border-top: 1.5px solid #444;
      margin: 16px 0;
    }
    .casting-section {
      background: #f5f8fa;
      padding: 60px 7vw 40px 7vw;
      min-height: 250px;
      position: relative;
    }
    .casting-title {
      position: absolute;
      right: 7vw;
      top: 15px;
      font-size: 3vw;
      font-weight: bold;
      color: #121212;
      letter-spacing: -2px;
    }
    .casting-cards {
      display: flex;
      gap: 32px;
      margin-top: 65px;
      justify-content: start;
      align-items: flex-start;
    }
    .casting-card {
      background: #fff;
      border-radius: 12px;
      box-shadow: 0 4px 18px rgba(30,30,30,.07);
      padding: 18px 18px 16px 18px;
      width: 300px;
      display: flex;
      flex-direction: column;
      align-items: start;
    }
    .casting-card img {
      width: 100%;
      height: 158px;
      object-fit: cover;
      border-radius: 8px;
      margin-bottom: 12px;
      background: #d8d8d8;
    }
    .casting-name {
      font-size: 1.2vw;
      font-weight: bold;
      color: #222;
      margin-bottom: 7px;
    }
    .casting-desc {
      font-size: 1vw;
      color: #333;
    }
    .cases-section {
      background: #222;
      color: #fff;
      padding: 60px 7vw 40px 7vw;
      min-height: 250px;
    }
    .cases-title {
      font-size: 3vw;
      font-weight: bold;
      text-align: right;
      margin-bottom: 38px;
      letter-spacing: -2px;
      color: #ccc;
    }
    .cases-grid {
      display: flex;
      gap: 32px;
      justify-content: start;
    }
    .case-card {
      background: #232323;
      border-radius: 14px;
      box-shadow: 0 4px 16px rgba(20,20,20,.18);
      padding: 24px 22px 22px 22px;
      width: 292px;
      min-width: 220px;
      display: flex;
      flex-direction: column;
    }
    .case-header {
      display: flex;
      align-items: baseline;
      gap: 10px;
      margin-bottom: 10px;
    }
    .case-year {
      font-size: 1.1vw;
      font-weight: 600;
      color: #e9e9e9;
      letter-spacing: 1px;
    }
    .case-name {
      font-size: 1.1vw;
      font-weight: bold;
      color: #fafafa;
      letter-spacing: -.5px;
    }
    .case-list {
      font-size: 1vw;
      color: #dedede;
      margin-top: 11px;
      margin-bottom: 2px;
      padding-left: 18px;
    }
    .case-list li {
      margin-bottom: 7px;
      line-height: 1.36;
    }
    .case-card video {
      border-radius: 12px;
      margin-bottom: 10px;
      background: #161616;
      box-shadow: 0 7px 26px rgba(0, 0, 0, 0.11);
    }
    .parceiros-section {
      background: #575757;
      color: #fff;
      padding: 65px 7vw 52px 7vw;
      min-height: 320px;
    }
    .parceiros-title {
      font-size: 2.6vw;
      font-weight: bold;
      color: #fff;
      margin-bottom: 30px;
    }
    .parceiros-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      grid-template-rows: 1fr 1fr;
      gap: 32px 38px;
    }
    .parceiro-card {
      display: flex;
      align-items: start;
      background: #f5f8fa;
      border-radius: 14px;
      padding: 20px 18px 15px 18px;
      min-height: 140px;
      color: #222;
      box-shadow: 0 3px 14px rgba(33, 33, 33, 0.11);
    }
    .parceiro-img {
      width: 88px;
      height: 88px;
      object-fit: contain;
      margin-right: 18px;
      border-radius: 9px;
      background: #e2e2e2;
    }
    .parceiro-info {
      display: flex;
      flex-direction: column;
      justify-content: start;
    }
    .parceiro-nome {
      font-size: 1.1vw;
      font-weight: bold;
      color: #222;
      margin-bottom: 3px;
      line-height: 1.22;
    }
    .parceiro-texto {
      font-size: 1vw;
      color: #575757;
    }
    .contato-section {
      background: #ecedee;
      color: #444;
      padding: 70px 7vw 50px 7vw;
      min-height: 220px;
      text-align: left;
    }
    .contato-title {
      font-size: 2.5vw;
      font-weight: bold;
      margin-bottom: 30px;
      color: #232323;
    }
    .contato-text {
      font-size: 1.1vw;
      margin-bottom: 40px;
      color: #555;
    }
    .contato-canais {
      display: flex;
      gap: 70px;
      justify-content: left;
      align-items: center;
    }
    .contato-card {
      display: flex;
      flex-direction: column;
      align-items: center;
      font-size: 1.08vw;
      font-weight: 500;
      color: #232323;
    }
    .contato-img {
      width: 62px;
      height: 62px;
      object-fit: contain;
      margin-bottom: 14px;
      border-radius: 16px;
      background: #dbdbdb;
    }
    @media (max-width:1050px) {
      .parceiros-grid {
        grid-template-columns: 1fr;
        grid-template-rows: none;
      }
      .parceiro-card {
        flex-direction: column;
        align-items: center;
      }
      .parceiro-img {
        margin-right: 0;
        margin-bottom: 10px;
      }
    }
    @media (max-width: 940px) {
      .cases-title,
      .casting-title {
        font-size: 2em;
      }
      .cases-grid,
      .casting-cards {
        flex-direction: column;
        gap: 20px;
        margin-top: 45px;
      }
      .casting-card,
      .case-card {
        width: 100%;
      }
    }
    @media (max-width: 850px) {
      .section,
      .servicos-section {
        flex-direction: column;
      }
      .section img,
      .section video {
        width: 100%;
        max-width: 100%;
        margin-bottom: 14px;
      }
      .content {
        padding-left: 4vw;
      }
      .servicos-logo-area img {
        max-width: 200px;
      }
      .servicos-list-area h2 {
        font-size: 24px;
      }
    }
    @media (max-width: 900px) {
      .contato-title {
        font-size: 2em;
      }
      .contato-canais {
        flex-direction: column;
        gap: 20px;
      }
    }
  </style>
</head>
<body>
  <!-- Página Inicial: Video fundo corrigido do Google Drive -->
  <video autoplay muted loop class="video-bg">
    <source src="https://drive.google.com/uc?id=1Ed0aT1tOoadzoHXNUeiPoH6BP6C9bs5N&export=download" type="video/mp4" />
    Seu navegador não suporta vídeo em background.
  </video>
  <div class="overlay"></div>
  <div class="content">
    <div class="subtitle">SEJA BEM VINDO A SEU NOVO LABORATÓRIO DE CONEXÕES</div>
    <div class="title">HubLab Agency</div>
  </div>
  <!-- Segunda página: Sobre com vídeo -->
  <div class="section" id="sobre">
    <div class="text-box">
      <h2>Sobre a HubLab</h2>
      <div class="section-title">Nossa História</div>
      <p>Fundada para conectar influenciadores e marcas com eficiência e criatividade, a HubLab nasceu da paixão por transformar relações digitais em parcerias reais e de sucesso. Desde o início, nosso foco é potencializar o impacto dos nossos clientes, criando estratégias personalizadas e inovadoras.</p>
      <div class="section-title">Nossa Missão</div>
      <p>Ser uma ponte que impulsiona talentos e marcas, fomentando conexões autênticas e resultados concretos no universo digital e esportivo.</p>
      <div class="section-title">Nossos Valores</div>
      <ul>
        <li><strong>Inovação:</strong> Buscamos soluções criativas e tecnologicamente avançadas.</li>
        <li><strong>Transparência:</strong> Construímos relações claras e honestas.</li>
        <li><strong>Paixão:</strong> Apaixonados por esporte, comunicação e crescimento conjunto.</li>
        <li><strong>Compromisso:</strong> Entrega e excelência acima das expectativas.</li>
      </ul>
    </div>
    <video controls style="flex:1; max-width:480px; margin-left: 10px; border-radius: 20px;" preload="metadata" poster="">
      <source src="https://drive.google.com/uc?id=1NJRzTqMVrkFQA3vnQHdxxdxiWEQVc--l&export=download" type="video/mp4" />
      Seu navegador não suporta vídeo.
    </video>
  </div>
  <!-- Terceira página - Emblema e serviços -->
  <div class="servicos-section">
    <div class="servicos-logo-area">
      <img
        src="https://drive.google.com/uc?id=18gnG_pnG_g9c9S1HxDrAIAKKWU1PFvad&export=download"
        alt="HubLab Logo"
      />
    </div>
    <div class="servicos-list-area">
      <h2>NOSSOS SERVIÇOS</h2>
      <hr />
      <div class="servico-bloco">
        <div class="servico-titulo">GESTÃO DE INFLUENCIADORES</div>
        <div class="servico-texto">Conectamos marcas e influenciadores para criar campanhas autênticas que gerem resultados reais. Oferecemos análise, planejamento e acompanhamento completo das parcerias para maximizar o engajamento.</div>
      </div>
      <hr />
      <div class="servico-bloco">
        <div class="servico-titulo">CONSULTORIA ESTRATÉGICA</div>
        <div class="servico-texto">Auxiliamos na construção de estratégias digitais para ampliar o alcance e impacto das campanhas, com base em dados, tendências e boas práticas do mercado.</div>
      </div>
      <hr />
      <div class="servico-bloco">
        <div class="servico-titulo">CRIAÇÃO E PRODUÇÃO DE CONTEÚDO</div>
        <div class="servico-texto">Desenvolvemos conteúdos personalizados para redes sociais, vídeos e outras mídias de identidade digital, sempre alinhados à marca e ao público-alvo.</div>
      </div>
      <hr />
      <div class="servico-bloco">
        <div class="servico-titulo">GESTÃO DE PARCERIAS E EVENTOS</div>
        <div class="servico-texto">Organizamos e coordenamos eventos exclusivos e parcerias estratégicas que fortalecem a presença e o relacionamento da marca no mercado.</div>
      </div>
    </div>
  </div>
  <!-- Quarta página - Casting -->
  <div class="casting-section">
    <h2 class="casting-title">Casting</h2>
    <div class="casting-cards">
      <div class="casting-card">
        <img
          src="https://drive.google.com/uc?id=184nOyDPKszG6e94qhGL_e8ZVkvunfkmj&export=download"
          alt="Nathan Braga"
        />
        <div class="casting-name">Nathan Braga</div>
        <div class="casting-desc">
          A gripping coastal thriller that masterfully combines the serene charm
          of a coastal setting with an enthralling mystery.
        </div>
      </div>
      <div class="casting-card">
        <img
          src="https://drive.google.com/uc?id=1o5qinP1K1fhwFv7rAQEJpfODEmhWKk5Q&export=download"
          alt="Everton Lopes"
        />
        <div class="casting-name">Everton Lopes</div>
        <div class="casting-desc">
          A mind-bending psychological thriller that follows a detective on a
          race against time to solve a series of cryptic and interconnected
          mysteries.
        </div>
      </div>
      <div class="casting-card">
        <img
          src="https://drive.google.com/uc?id=1ZtXFTa3jwHSUVdYg7n-s1VqSb58Qv7js&export=download"
          alt="Nathanflix"
        />
        <div class="casting-name">Nathanflix</div>
        <div class="casting-desc">
          A suspenseful noir-inspired thriller where a private investigator delves
          into a web of conspiracy and intrigue in the dimly lit streets of a
          mysterious city.
        </div>
      </div>
    </div>
  </div>
  <!-- Quinta página - Cases de sucesso -->
  <div class="cases-section">
    <h2 class="cases-title">Cases de sucesso</h2>
    <div class="cases-grid">
      <div class="case-card">
        <div class="case-header">
          <span class="case-year">2024</span>
          <span class="case-name">Canal Nois é Pobre</span>
        </div>
        <video controls poster="" style="width: 100%; height: 162px">
          <source src="https://drive.google.com/uc?id=1p3R6HV1MSUCUcgTIoMomysOinbziPp9i&export=download" type="video/mp4" />
        </video>
        <ul class="case-list">
          <li><strong>Sentido:</strong> Conteúdo de entretenimento para público jovem, envolvendo brinquedos, ação e personagens populares.</li>
          <li><strong>Métricas típicas:</strong> Vídeos desse tipo costumam ter boa retenção e visualizações na casa das dezenas a centenas de milhares, dependendo da promoção e alcance orgânico.</li>
        </ul>
      </div>
      <div class="case-card">
        <div class="case-header">
          <span class="case-year">2025</span>
          <span class="case-name">Nathan Futebol</span>
        </div>
        <video controls poster="" style="width: 100%; height: 162px">
          <source src="https://drive.google.com/uc?id=1DacYnlnTd8H_MXTQiSMubiwgVixkwxvw&export=download" type="video/mp4" />
        </video>
        <ul class="case-list">
          <li><strong>Sentido:</strong> Vídeo curto voltado para engajamento esportivo, pode ser um jogo, treino ou destaque futebolístico com apelo visual e emocional.</li>
          <li><strong>Métricas típicas:</strong> Em rolos de influenciadores populares, as visualizações podem variar de dezenas a centenas de milhares, com bom número de curtidas e compartilhamentos.</li>
        </ul>
      </div>
      <div class="case-card">
        <div class="case-header">
          <span class="case-year">2025</span>
          <span class="case-name">Detto.galo</span>
        </div>
        <video controls poster="" style="width: 100%; height: 162px">
          <source src="https://drive.google.com/uc?id=1uqTdW_UWFQZPEZdr5rKjX4ZnPc1diY_w&export=download" type="video/mp4" />
        </video>
        <ul class="case-list">
          <li><strong>Sentido:</strong> Algum momento de ação, humor ou informação relevante que conecta com o público de futebol.</li>
          <li><strong>Métricas típicas:</strong> Visualizações regulares com altas taxas de engajamento em comentários e economias, importantes para o alcance orgânico.</li>
        </ul>
      </div>
    </div>
  </div>
  <!-- Sexta página - Nossos Parceiros -->
  <div class="parceiros-section">
    <h2 class="parceiros-title">Nossos Parceiros</h2>
    <div class="parceiros-grid">
      <div class="parceiro-card">
        <img
          src="https://drive.google.com/uc?id=1ysQP4oOqIMl6dMKVhSyVFNoPzoDRT4-O&export=download"
          alt="Parceiro"
          class="parceiro-img"
        />
        <div class="parceiro-info">
          <div class="parceiro-nome">
            <strong>O primeiro</strong><br />É sempre mais especial
          </div>
          <div class="parceiro-texto">
            Junte-se a nós para construir histórias de sucesso, ampliar visibilidade e impactar o mercado com criatividade e inovação. Aqui, parceiros não são apenas nomes, são verdadeiros aliados na jornada para transformar ideias em ações que gerem valor real.
          </div>
        </div>
      </div>
      <div class="parceiro-card">
        <img
          src="https://drive.google.com/uc?id=1ysQP4oOqIMl6dMKVhSyVFNoPzoDRT4-O&export=download"
          alt="Parceiro"
          class="parceiro-img"
        />
        <div class="parceiro-info">
          <div class="parceiro-nome">
            <strong>Seu lugar</strong><br />Já está reservado!
          </div>
          <div class="parceiro-texto">
            Junte-se a nós para construir histórias de sucesso, ampliar visibilidade e impactar o mercado com criatividade e inovação. Aqui, parceiros não são apenas nomes, são verdadeiros aliados na jornada para transformar ideias em ações que gerem valor real.
          </div>
        </div>
      </div>
      <div class="parceiro-card">
        <img
          src="https://drive.google.com/uc?id=1ysQP4oOqIMl6dMKVhSyVFNoPzoDRT4-O&export=download"
          alt="Parceiro"
          class="parceiro-img"
        />
        <div class="parceiro-info">
          <div class="parceiro-nome">
            <strong>esperamos ansiosos</strong><br />A sua parceria
          </div>
          <div class="parceiro-texto">
            Junte-se a nós para construir histórias de sucesso, ampliar visibilidade e impactar o mercado com criatividade e inovação. Aqui, parceiros não são apenas nomes, são verdadeiros aliados na jornada para transformar ideias em ações que gerem valor real.
          </div>
        </div>
      </div>
      <div class="parceiro-card">
        <img
          src="https://drive.google.com/uc?id=1ysQP4oOqIMl6dMKVhSyVFNoPzoDRT4-O&export=download"
          alt="Parceiro"
          class="parceiro-img"
        />
        <div class="parceiro-info">
          <div class="parceiro-nome"><strong>seja</strong><br />nosso parceiro</div>
          <div class="parceiro-texto">
            Junte-se a nós para construir histórias de sucesso, ampliar visibilidade e impactar o mercado com criatividade e inovação. Aqui, parceiros não são apenas nomes, são verdadeiros aliados na jornada para transformar ideias em ações que gerem valor real.
          </div>
        </div>
      </div>
    </div>
  </div>
  <!-- Última página - Contato -->
  <div class="contato-section">
    <h2 class="contato-title">Fale Conosco</h2>
    <p class="contato-text">
      Quer saber mais sobre como o HubLab pode transformar suas parcerias e
      fortalecer sua presença digital? Estamos prontos para ouvir você!<br />
      Utilize nossos canais diretamente para falar com nossa equipe. Será um
      prazer ajudar a sua marca a crescer!
    </p>
    <div class="contato-canais">
      <div class="contato-card">
        <img
          src="https://drive.google.com/uc?id=1UzMmSIC8_3skln89BIvUj4TOm9S4ZC9W&export=download"
          alt="Instagram"
          class="contato-img"
        />
        <div>@hublab.agency</div>
      </div>
      <div class="contato-card">
        <img
          src="https://drive.google.com/uc?id=1lql_0XtjfN4b0e3Zgt6-aN1Va-ncAOzR&export=download"
          alt="Email"
          class="contato-img"
        />
        <div>agency.hublab@gmail.com</div>
      </div>
      <div class="contato-card">
        <img
          src="https://drive.google.com/uc?id=1lql_0XtjfN4b0e3Zgt6-aN1Va-ncAOzR&export=download"
          alt="WhatsApp"
          class="contato-img"
        />
        <div>+55 (38) 99121-1446</div>
      </div>
    </div>
  </div>
</body>
</html>
