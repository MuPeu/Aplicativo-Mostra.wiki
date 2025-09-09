<h1>PAGES (Widgets e Mapeamento)</h1>

<h2>Navegação e Rotas</h2>
<ul>
  <li><b>MaterialApp</b> (em <code>main.dart</code>):
    <ul>
      <li><b>initialRoute:</b> <code>'/'</code></li>
      <li><b>routes:</b> <code>'/' → Home</code>, <code>'/alien' → PageAlien</code>, <code>'/fnaf' → PageFnaf</code></li>
      <li><b>Outras telas:</b> <code>PageFnafJson</code> é aberta via <code>Navigator.push(MaterialPageRoute)</code> (não tem rota nomeada).</li>
      <li><b>Tema:</b> <code>ThemeData.dark().copyWith(scaffoldBackgroundColor: Colors.white)</code></li>
    </ul>
  </li>
</ul>

<hr/>

<h2>Tela Inicial (Home)</h2>
<div align="center">
  <img src="https://github.com/user-attachments/assets/93be9eb3-5631-42e9-888a-b0e2e7d5e062" alt="Imagem - Tela Inicial" width="33%">
</div>

<h3>Finalidade</h3>
<p>Apresentar cards de jogos e um card extra para abrir a lista de todos os FNAFs carregada via JSON.</p>

<h3>Árvore de Widgets (resumo)</h3>
<pre>
Scaffold
└─ Column
   ├─ Container (header customizado, fundo preto)
   └─ Expanded
      └─ SingleChildScrollView
         └─ Column
            ├─ GestureDetector → Card "FNAF Sister Location" → PageFnaf
            ├─ GestureDetector → Card "Alien: Isolation" → PageAlien
            └─ GestureDetector → Card "Ver Todos os FNAFs" → PageFnafJson
</pre>

<h3>Header (custom)</h3>
<ul>
  <li><b>Container</b> (cor: <code>Colors.black</code>) com <b>Row</b></li>
  <li>Botão (esquerda): <b>IconButton</b> com <b>Image.asset</b> (<code>src/assets/imgs/cracked_alien_skull.png</code>) → <code>Navigator.push(... Home())</code></li>
  <li>Busca (centro): <b>Stack</b> com <b>Container</b> (canto arredondado) + <b>Image.asset</b> da lupa (<code>src/assets/imgs/magnify.png</code>)</li>
  <li>Menu (direita): <b>Image.asset</b> (<code>src/assets/imgs/menu.png</code>)</li>
</ul>

<h3>Elementos e Mapeamento</h3>
<table>
  <thead>
    <tr>
      <th>Elemento Visual</th><th>Widget</th><th>Classe/Método</th><th>Dados (Fonte)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Card "FNAF Sister Location"</td>
      <td><code>GestureDetector</code> + <code>Container</code> + <code>Row</code> + <code>Image.asset</code> + <code>Text</code></td>
      <td><code>Home</code> → <code>onTap</code> com <code>Navigator.push(... PageFnaf())</code></td>
      <td>Strings e <code>Image.asset('src/assets/imgs/sister_location.png')</code></td>
    </tr>
    <tr>
      <td>Card "Alien: Isolation"</td>
      <td>Mesmo padrão do card acima</td>
      <td><code>Home</code> → <code>onTap</code> com <code>Navigator.push(... PageAlien())</code></td>
      <td>Strings e <code>Image.asset('src/assets/imgs/alien_isolation.png')</code></td>
    </tr>
    <tr>
      <td>Card "Ver Todos os FNAFs"</td>
      <td>Mesmo padrão de card</td>
      <td><code>Home</code> → <code>onTap</code> com <code>Navigator.push(... PageFnafJson())</code></td>
      <td>Texto explicativo + <code>Image.asset('src/assets/imgs/fnaf_collection.png')</code></td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>Tela FNAF (PageFnaf)</h2>
<div align="center">
  <img src="https://github.com/user-attachments/assets/b3a198e5-2634-4e05-a1a1-393e86c35a55" alt="Imagem - Tela Jogo - FNAF" width="33%">
</div>

<h3>Finalidade</h3>
<p>Exibir informações do jogo (desenvolvedor, gênero, datas, elenco etc.) e as mecânicas, em layout rolável.</p>

<h3>Árvore de Widgets (resumo)</h3>
<pre>
Scaffold
└─ SafeArea
   └─ SingleChildScrollView
      └─ Column
         ├─ Container (header custom)
         ├─ Image.asset('src/assets/imgs/fnaf.png')
         ├─ sectionTitle('...') + sectionRichText([...])
         └─ mechanicsItem(imagePath, title, description) × N
</pre>

<h3>Helpers / Métodos (na própria tela)</h3>
<ul>
  <li><code>Widget sectionTitle(String title)</code> — renderiza títulos de seção.</li>
  <li><code>Widget sectionRichText(List&lt;TextSpan&gt; spans)</code> — usa <code>Text.rich</code> com <code>boldText</code>/<code>normalText</code>.</li>
  <li><code>TextSpan boldText(String)</code> e <code>normalText(String)</code>.</li>
  <li><code>Widget mechanicsItem({required String imagePath, required String title, required String description})</code> — <b>Row</b> com <code>Image.asset</code> + textos.</li>
</ul>

<h3>Seções e Mapeamento</h3>
<table>
  <thead>
    <tr>
      <th>Seção</th><th>Widget</th><th>Método</th><th>Dados (Fonte)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Direção e Produção</td><td><code>Text.rich</code></td><td><code>sectionRichText()</code></td><td>Strings no código</td></tr>
    <tr><td>Empresa/Estúdio</td><td><code>Text.rich</code></td><td><code>sectionRichText()</code></td><td>Strings no código</td></tr>
    <tr><td>Gênero / Datas / Elenco / Trailer / Site</td><td><code>Text</code> + <code>Text.rich</code></td><td><code>sectionTitle()</code> / <code>sectionRichText()</code></td><td>Strings no código</td></tr>
    <tr>
      <td>MECÂNICAS</td>
      <td><code>Row</code> + <code>Image.asset</code> + <code>Column</code> + <code>Text</code></td>
      <td><code>mechanicsItem()</code></td>
      <td>
        Ícones: <code>portas.png</code>, <code>camera.png</code>, <code>foxy_jumpscare.gif</code>, <code>choque.png</code>, <code>audio.png</code>, <code>data_hora.png</code>;<br/>
        Títulos: "Portas", "Câmera", "Jumpscare", "Choque", "Áudio", "Horas / Noites"
      </td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>Tela Alien: Isolation (PageAlien)</h2>
<div align="center">
  <img src="https://github.com/user-attachments/assets/35241348-8990-4e09-9d31-4b978a228b22" alt="Imagem - Tela Jogo - Alien" width="33%">
</div>

<h3>Finalidade</h3>
<p>Exibir sinopse, informações gerais e mecânicas do jogo Alien: Isolation.</p>

<h3>Árvore de Widgets (resumo)</h3>
<pre>
Scaffold
└─ Column
   ├─ Container (header custom)
   ├─ Image.asset('src/assets/imgs/alien.png')
   └─ Expanded
      └─ SingleChildScrollView
         └─ Column
            ├─ Text('ALIEN: Isolation') (título)
            ├─ Text.rich (sinopse e descrições em blocos)
            └─ Rows de mecânicas (imagem + textos)
</pre>

<h3>Seções e Mapeamento</h3>
<table>
  <thead>
    <tr>
      <th>Seção</th><th>Widget</th><th>Classe/Método</th><th>Dados (Fonte)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Sinopse e Descrições</td><td><code>Text.rich</code> com <code>TextSpan</code></td><td><code>PageAlien</code> (inline)</td><td>Strings no código</td></tr>
    <tr><td>Direção e Produção / Estúdio / Gênero / Data / Elenco / Trailer / Site</td><td><code>Text</code> e <code>Text.rich</code></td><td><code>PageAlien</code> (inline)</td><td>Strings no código</td></tr>
    <tr>
      <td>MECÂNICAS</td>
      <td><code>Row</code> + <code>Image.asset</code> + <code>Column</code> + <code>Text</code></td>
      <td><code>PageAlien</code> (inline)</td>
      <td>Títulos: "Interação com o Ambiente", "Tensão Atmosférica", "Furtividade"; ícones como <code>interacao_ambiente.png</code>, <code>tensao.png</code> etc.</td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>Tela "Todos os FNAFs" (JSON) — PageFnafJson</h2>

<h3>Finalidade</h3>
<p>Carregar e listar jogos da franquia a partir de JSON, com detalhes em diálogo.</p>

<h3>Árvore de Widgets (resumo)</h3>
<pre>
StatefulWidget (PageFnafJson)
└─ Future&lt;List&lt;FnafGame&gt;&gt; _jogosFuture (carregado via rootBundle)
└─ Scaffold
   ├─ Container (header custom com botão voltar)
   └─ Expanded
      └─ FutureBuilder&lt;List&lt;FnafGame&gt;&gt;
         └─ LayoutBuilder → Padding → Column
            ├─ Text('Lista de jogos (vinda do JSON)')
            └─ Expanded
               └─ ListView.separated
                  └─ Card → ListTile (title/subtitle/trailing)
                     └─ onTap → _showDetails(jogo) → AlertDialog
</pre>

<h3>Elementos e Mapeamento</h3>
<table>
  <thead>
    <tr>
      <th>Elemento</th><th>Widget</th><th>Classe/Método</th><th>Dados (Fonte)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Lista de jogos</td>
      <td><code>ListView.separated</code> com <code>Card</code> + <code>ListTile</code></td>
      <td><code>_PageFnafJsonState</code></td>
      <td><b>JSON</b> carregado via <code>rootBundle</code> → modelo <code>FnafGame</code> (<code>models/fnaf.dart</code>)</td>
    </tr>
    <tr>
      <td>Detalhes do jogo</td>
      <td><code>AlertDialog</code> com <code>SingleChildScrollView</code> + <code>Column</code></td>
      <td><code>_showDetails(BuildContext, FnafGame)</code></td>
      <td>Campos do objeto: <code>jogo</code>, <code>nome</code>, <code>epoca</code>, listas <code>animatronics</code> e <code>comercio</code></td>
    </tr>
  </tbody>
</table>

<h3>Observações</h3>
<ul>
<li>Os headers são <b>customizados</b> com <code>Container</code> + <code>Row</code>, não <code>AppBar</code>.</li>
<li>Assets utilizados (exemplos): <code>src/assets/imgs/cracked_alien_skull.png</code>, <code>magnify.png</code>, <code>menu.png</code>, <code>fnaf.png</code>, <code>sister_location.png</code>, <code>alien_isolation.png</code>, <code>fnaf_collection.png</code>.</li>
<li>A tela <b>PageFnafJson</b> foi desenvolvida como um recurso extra para demonstrar o carregamento de dados a partir de JSON. Por isso, ela não faz parte do protótipo original no Figma — foi uma adaptação improvisada para complementar a entrega.</li>
</ul>
