<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tesouraria UMADAG - Departamento de Jovens</title>
    <link rel="stylesheet" href="styles.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.15/jspdf.plugin.autotable.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.3.0/papaparse.min.js"></script>
</head>
<body>
    <div class="container">
        <header>
            <h1>Tesouraria UMADAG</h1>
            <nav>
                <button onclick="showSection('entrada')">Entrada</button>
                <button onclick="showSection('saida')">Saída</button>
                <button onclick="showSection('relatorio')">Relatório</button>
                <button onclick="showSection('importacao')">Importação</button>
            </nav>
        </header>

        <main>
            <section id="entrada" class="active">
                <h2>Registro de Entrada</h2>
                <form id="entradaForm">
                    <input type="date" id="dataEntrada" required>
                    <input type="number" id="valorEntrada" placeholder="Valor" step="0.01" required>
                    <select id="categoriaEntrada" required>
                        <option value="">Selecione a Categoria</option>
                        <option value="Ofertas">Ofertas</option>
                        <option value="Mensalidade">Mensalidade</option>
                        <option value="Eventos">Eventos</option>
                        <option value="Receita">Receita</option>
                    </select>
                    <textarea id="descricaoEntrada" placeholder="Descrição"></textarea>
                    <button type="submit">Registrar Entrada</button>
                </form>
            </section>

            <section id="saida" class="hidden">
                <h2>Registro de Saída</h2>
                <form id="saidaForm">
                    <input type="date" id="dataSaida" required>
                    <input type="number" id="valorSaida" placeholder="Valor" step="0.01" required>
                    <select id="categoriaSaida" required>
                        <option value="">Selecione a Categoria</option>
                        <option value="Material">Material</option>
                        <option value="Eventos">Eventos</option>
                        <option value="Transporte">Transporte</option>
                        <option value="Gerais">Gerais</option>
                    </select>
                    <textarea id="descricaoSaida" placeholder="Descrição"></textarea>
                    <button type="submit">Registrar Saída</button>
                </form>
            </section>

            <section id="relatorio" class="hidden">
                <h2>Relatório Financeiro</h2>
                <div class="filtro-mes-relatorio">
                    <label for="mesVisualizacaoRelatorio">Filtrar por Mês e Ano:</label>
                    <select id="mesVisualizacaoRelatorio">
                        <option value="">Todos os Meses</option>
                        <option value="0">Janeiro</option>
                        <option value="1">Fevereiro</option>
                        <option value="2">Março</option>
                        <option value="3">Abril</option>
                        <option value="4">Maio</option>
                        <option value="5">Junho</option>
                        <option value="6">Julho</option>
                        <option value="7">Agosto</option>
                        <option value="8">Setembro</option>
                        <option value="9">Outubro</option>
                        <option value="10">Novembro</option>
                        <option value="11">Dezembro</option>
                    </select>
                    <input type="number" id="anoVisualizacaoRelatorio" placeholder="Ano" min="2000" max="2099">
                </div>
                <div class="selecao-relatorio">
                    <label for="mesRelatorio">Selecione o Mês:</label>
                    <select id="mesRelatorio">
                        <option value="">Selecione um Mês</option>
                        <option value="0">Janeiro</option>
                        <option value="1">Fevereiro</option>
                        <option value="2">Março</option>
                        <option value="3">Abril</option>
                        <option value="4">Maio</option>
                        <option value="5">Junho</option>
                        <option value="6">Julho</option>
                        <option value="7">Agosto</option>
                        <option value="8">Setembro</option>
                        <option value="9">Outubro</option>
                        <option value="10">Novembro</option>
                        <option value="11">Dezembro</option>
                    </select>
                    <label for="anoRelatorio">Ano:</label>
                    <input type="number" id="anoRelatorio" min="2000" max="2099">
                    
                    <div class="upload-logo">
                        <label for="logoUpload">Carregar Logo:</label>
                        <input type="file" id="logoUpload" accept="image/*">
                    </div>
                    
                    <button onclick="gerarRelatorioPDFPersonalizado()">Gerar Relatório PDF</button>
                </div>
                
                <div class="resumo">
                    <div class="card">
                        <h3>Total Mês Anterior</h3>
                        <p id="totalMesAnterior">R$ 0,00</p>
                    </div>
                    <div class="card">
                        <h3>Total Mês Atual</h3>
                        <p id="totalMesAtual">R$ 0,00</p>
                    </div>
                    <div class="card">
                        <h3>Saldo Restante</h3>
                        <p id="saldoRestante">R$ 0,00</p>
                    </div>
                </div>
                
                <div class="relatorio-detalhado">
                    <h3>Entradas</h3>
                    <table id="tabelaEntradas">
                        <thead>
                            <tr>
                                <th>Data</th>
                                <th>Categoria</th>
                                <th>Descrição</th>
                                <th>Valor</th>
                            </tr>
                        </thead>
                        <tbody id="corpoTabelaEntradas"></tbody>
                        <tfoot>
                            <tr>
                                <td colspan="3"><strong>Total de Entradas</strong></td>
                                <td id="totalEntradas">R$ 0,00</td>
                            </tr>
                        </tfoot>
                    </table>

                    <h3>Saídas</h3>
                    <table id="tabelaSaidas">
                        <thead>
                            <tr>
                                <th>Data</th>
                                <th>Categoria</th>
                                <th>Descrição</th>
                                <th>Valor</th>
                            </tr>
                        </thead>
                        <tbody id="corpoTabelaSaidas"></tbody>
                        <tfoot>
                            <tr>
                                <td colspan="3"><strong>Total de Saídas</strong></td>
                                <td id="totalSaidas">R$ 0,00</td>
                            </tr>
                        </tfoot>
                    </table>
                </div>

                <canvas id="graficoFinanceiro"></canvas>
            </section>

            <section id="importacao" class="hidden">
                <h2>Importação de Arquivos</h2>
                <div class="upload-container">
                    <div class="upload-section xml-upload">
                        <h3>Importar XML</h3>
                        <input type="file" id="xmlFileInput" accept=".xml" onchange="importarArquivo('xml')">
                    </div>
                    <div class="upload-section csv-upload">
                        <h3>Importar CSV</h3>
                        <input type="file" id="csvFileInput" accept=".csv" onchange="importarArquivo('csv')">
                    </div>
                    <div class="upload-section pdf-upload">
                        <h3>Importar PDF</h3>
                        <input type="file" id="pdfFileInput" accept=".pdf" onchange="importarArquivo('pdf')">
                    </div>
                </div>
                <div id="importacaoResultado"></div>
            </section>
        </main>
    </div>

    <script src="app.js"></script>
    <script src="importacao.js"></script>
</body>
</html>