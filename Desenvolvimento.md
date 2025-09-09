<h2>Estrutura do Projeto</h2>
<p>
O aplicativo foi desenvolvido em <b>Flutter</b>, utilizando a linguagem <b>Dart</b>. A estrutura do projeto está organizada em páginas
e widgets reutilizáveis, com cada tela representada por uma classe específica:
</p>

<ul>
  <li><code>main.dart</code>: ponto de entrada da aplicação, define tema e rotas iniciais.</li>
  <li><code>home.dart</code>: tela principal, contendo carrossel e lista de jogos.</li>
  <li><code>page_fnaf.dart</code> e <code>page_alien.dart</code>: páginas de detalhe dos jogos principais.</li>
  <li><code>page_fnaf_json.dart</code>: página extra que carrega dados de um arquivo JSON.</li>
  <li><code>models/fnaf.dart</code>: classe modelo para representar jogos da franquia FNAF a partir do JSON.</li>
</ul>

<h2>Implementação</h2>
<p>
Os dados de cada jogo são exibidos dinamicamente, vindos de objetos (ou de JSON no caso da tela <code>PageFnafJson</code>).
O design foi implementado com <code>Scaffold</code>, <code>AppBar</code> e <code>Drawer</code> para navegação, além de <code>ListView</code>
e <code>SingleChildScrollView</code> para exibição dos conteúdos.
</p>

<p>
O carregamento do JSON foi feito utilizando <code>rootBundle.loadString()</code>, seguido de <code>jsonDecode()</code>
para transformar os dados em objetos do tipo <code>FnafGame</code>.
</p>

<p>
O repositório público no GitHub contém todos os códigos organizados em pastas de <b>lib/</b> (aplicação principal),
<b>assets/</b> (arquivos JSON e imagens) e arquivos de configuração (<code>pubspec.yaml</code>).
</p>
