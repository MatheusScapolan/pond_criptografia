# Atividade Ponderada: Funções Criptográficas em Python (SHA-256 e AES-256)

**Módulo 5 | Software Descentralizado com Blockchain**
**Curso de Sistemas de Informação | Inteli**

Autor: **Matheus Henrique Scapolan Silva**

## Por que essa atividade foi proposta

O Módulo 5 do curso de Sistemas de Informação no Inteli tem como tema central o desenvolvimento de aplicações descentralizadas baseadas em tecnologia blockchain. Para construir ou entender qualquer sistema desse tipo, é essencial compreender as bases criptográficas que sustentam toda a cadeia: desde a maneira como as transações são identificadas de forma única, até como dados sensíveis são protegidos antes de serem armazenados ou transmitidos.

A criptografia é a razão pela qual a blockchain funciona. Sem funções de hash criptográficas, não existiria Merkle Tree, não existiria imutabilidade na cadeia de blocos, não existiria mecanismo de consenso baseado em Proof of Work. Sem criptografia simétrica como o AES-256, não seria possível proteger as chaves privadas que controlam o acesso a ativos digitais.

Esta atividade ponderada foi proposta com o objetivo de colocar em prática esses fundamentos: pesquisar as principais bibliotecas criptográficas disponíveis em Python, implementar ao menos dez testes que demonstrem o comportamento real dos algoritmos SHA-256 e AES-256, e produzir uma análise comparativa entre os dois com base nos resultados obtidos.

## Como essa atividade se encaixa no Módulo 5

O Módulo 5 cobre quatro grandes frentes de conhecimento que se integram ao longo do projeto: Matemática/Física (com foco em funções de hash e fatoração de números primos), Computação (blockchain, criptografia, smart contracts e protocolos de consenso), Negócios (criptoativos e finanças descentralizadas) e UX/Liderança.

Esta atividade se situa diretamente na frente de Matemática e Computação. Ao estudar o SHA-256, entende-se como as funções de dispersão funcionam matematicamente e por que são consideradas seguras: a irreversibilidade, a resistência a colisões e o efeito avalanche são propriedades formalmente definidas pelo **NIST FIPS 180-4** (National Institute of Standards and Technology, 2015) e verificadas empiricamente nos testes realizados aqui. Ao estudar o AES-256, compreende-se como a criptografia simétrica garante a confidencialidade de dados, o tipo de proteção que guarda chaves privadas de carteiras digitais e metadados fora da cadeia.

Os algoritmos estudados nesta atividade estão presentes no funcionamento do Bitcoin (SHA-256 no encadeamento de blocos e na Merkle Tree), do Ethereum (Keccak-256 como variante do SHA-3) e de qualquer sistema que armazene dados sensíveis em ambientes descentralizados. A atividade, portanto, serve como base técnica direta para decisões de projeto que serão tomadas ao longo do módulo.

## O que são SHA-256 e AES-256

**SHA-256**

O SHA-256 (Secure Hash Algorithm 256 bits) é uma função de hash criptográfica que recebe uma entrada de tamanho arbitrário e produz sempre uma saída de exatamente 256 bits (32 bytes), representada como 64 caracteres hexadecimais. Foi padronizado pelo **NIST no FIPS 180-4** (2015) como parte da família SHA-2 e é amplamente utilizado em sistemas de segurança, verificação de integridade de dados e blockchain.

As três propriedades que o tornam seguro são: a irreversibilidade (dado um hash, não é computacionalmente viável encontrar a mensagem original), a resistência a colisões (é inviável encontrar duas mensagens diferentes com o mesmo hash) e o efeito avalanche (qualquer alteração mínima na entrada altera cerca de 50% dos bits da saída de forma imprevisível), conforme descrito por **Paar e Pelzl (2010)** em *Understanding Cryptography*.

**AES-256**

O AES-256 (Advanced Encryption Standard com chave de 256 bits) é um algoritmo de criptografia simétrica padronizado pelo **NIST no FIPS 197** (2001). Ele opera em blocos de 128 bits com 14 rodadas de transformações matemáticas, utilizando uma chave de 256 bits que deve ser mantida em segredo por ambas as partes.

Diferentemente do SHA-256, o AES é reversível: quem possui a chave correta consegue recuperar a mensagem original. Segundo **Daemen e Rijmen (2002)** em *The Design of Rijndael*, os criadores do algoritmo que se tornou o AES, a segurança repousa sobre a impossibilidade prática de fatorar a função de rodada: com 2^256 chaves possíveis e operações não lineares em cada rodada, ataques de força bruta são computacionalmente inviáveis.

## Tecnologias utilizadas

**Python 3**

Toda a implementação foi desenvolvida e testada em Python 3.10+.

**hashlib e hmac**

Nativas do Python, fornecem o SHA-256 e a construção HMAC-SHA256 para autenticação de mensagens. Não requerem instalação adicional.

**cryptography**

Biblioteca externa mantida pela Python Cryptographic Authority (PyCA), considerada a referência para criptografia aplicada em Python. Oferece o AES-256 nos modos CBC e GCM, padding PKCS#7 e o PBKDF2-HMAC para derivação segura de chaves a partir de senhas.

**pandas**

Usada para organizar e exibir os resultados dos testes em formato de tabela ao final do notebook, facilitando a leitura e comparação dos resultados.

**Jupyter Notebook**

Os testes foram organizados em um arquivo `.ipynb` para facilitar a leitura, execução e documentação interativa. O formato de células permite combinar código executável, resultados e explicações em um único documento.

## Como a atividade foi resolvida

O ponto de partida foi estudar a documentação das bibliotecas e entender como cada algoritmo se comporta na prática. A partir daí, os testes foram organizados em dois blocos: sete testes cobrindo as propriedades e aplicações do SHA-256, e cinco testes cobrindo o AES-256. A divisão segue uma lógica de aplicação: o SHA-256 tem mais casos de uso direto em blockchain (encadeamento de blocos, Merkle Tree, autenticação de mensagens), enquanto o AES-256 é mais voltado à proteção de dados sensíveis fora da cadeia.

Os testes não se limitam a operações básicas: incluem simulação de encadeamento de blocos com detecção de adulteração, construção de Árvore de Merkle, autenticação de mensagens com HMAC, derivação de chaves com PBKDF2 e comparação entre os modos CBC e GCM. Cada teste é independente após o setup inicial e pode ser executado e entendido sem depender do estado de outras células (exceto as funções auxiliares de padding definidas no Teste 8, reutilizadas nos testes seguintes). Os comentários no código foram mantidos objetivos, marcando apenas os pontos onde a lógica não é autoexplicativa.

## Descrição detalhada dos testes

**Teste 1: Determinismo**

A mesma string é hasheada duas vezes e os resultados são comparados para confirmar que o SHA-256 é determinístico. Conforme descrito por **Nakamoto (2008)** no whitepaper do Bitcoin, essa propriedade é o fundamento que permite a qualquer nó da rede recalcular e verificar o hash de qualquer bloco de forma independente, sem a necessidade de uma autoridade central que confirme os resultados.

Resultado: os dois hashes são idênticos, confirmando que fatores externos como momento da execução, estado da memória ou sistema operacional não afetam a saída.

**Teste 2: Efeito Avalanche**

Duas strings que diferem apenas pela capitalização da primeira letra são submetidas ao SHA-256 e os hashes são comparados bit a bit. O resultado mostra que aproximadamente 50% dos 256 bits da saída são alterados por uma mudança de 1 bit na entrada, confirmando o efeito avalanche especificado pelo **NIST FIPS 180-4** (2015) e descrito por **Paar e Pelzl (2010)** como requisito de segurança de qualquer função de hash criptográfica.

Resultado: cerca de 128 bits diferentes de 256, próximo ao comportamento ideal de 50% de variação.

**Teste 3: Tamanho de Saída Sempre Fixo**

Quatro entradas de tamanhos radicalmente diferentes (string vazia, 1 caractere, 100 e 10.000 caracteres) são hasheadas e o tamanho da saída é verificado. Como observado por **Antonopoulos (2014)** em *Mastering Bitcoin*, essa propriedade é fundamental para a eficiência do blockchain: o cabeçalho de cada bloco armazena apenas os 32 bytes do hash das transações, independentemente do volume de dados que o bloco contém.

Resultado: todas as entradas produzem saídas de exatamente 256 bits (64 caracteres hexadecimais).

**Teste 4: Desempenho com Entradas de Tamanhos Variados**

O tempo médio de hashing é medido para volumes entre 100 bytes e 1 MB, com 200 repetições por medição. Segundo **Bernstein e Lange (2017)** em *Post-Quantum Cryptography*, em hardware com a extensão SHA-NI os tempos absolutos podem ser consideravelmente menores, mas a relação linear entre tamanho e tempo se mantém em qualquer implementação que siga o padrão FIPS 180-4.

Resultado: crescimento linear com o tamanho, mantendo-se em frações de milissegundo mesmo para 1 MB.

**Teste 5: Encadeamento de Hashes (Simulação de Blockchain)**

Uma cadeia de quatro blocos é construída incorporando o hash do anterior em cada bloco, e uma adulteração é simulada para verificar a detecção. Como descreve **Antonopoulos (2014)**, adulterar qualquer bloco passado invalida toda a cadeia a partir dele, e a versão adulterada seria rejeitada por consenso nos demais nós da rede que possuem a versão correta.

Resultado: a adulteração gera um hash completamente diferente do original, e a inconsistência é detectada imediatamente pela comparação.

**Teste 6: Árvore de Merkle**

Quatro transações são hasheadas individualmente e os hashes são combinados em pares nível a nível até restar a Merkle Root. A estrutura proposta por **Merkle (1988)** permite verificar a inclusão de uma transação com apenas O(log n) hashes em vez de O(n), conforme descrito por **Nakamoto (2008)**.

Resultado: a Merkle Root é gerada corretamente nível a nível, e a estrutura em árvore é exibida de forma legível.

**Teste 7: HMAC-SHA256**

Uma autorização de transferência é autenticada com HMAC-SHA256 e uma versão adulterada tenta ser validada com o mesmo código. O HMAC padrão, definido pelo **NIST FIPS 198-1** (2008), garante que sem a chave correta é impossível gerar um código de autenticação válido para qualquer mensagem. O uso de `hmac.compare_digest` em vez de `==` evita ataques de temporização, conforme alertado por **Ferguson, Schneier e Kohno (2010)**.

Resultado: a mensagem adulterada não é autenticada e a comparação retorna `False`.

**Teste 8: Cifragem e Decifragem com AES-256-CBC**

Uma mensagem confidencial é cifrada e depois decifrada com AES-256 no modo CBC, confirmando a reversibilidade do algoritmo. O padding PKCS#7 é aplicado automaticamente pela biblioteca para completar o último bloco de 16 bytes, conforme padronizado por **Daemen e Rijmen (2002)**.

Resultado: o texto cifrado é ilegível e a decifragem restaura a mensagem original com perfeição.

**Teste 9: Mesma Mensagem, Chaves Diferentes**

A mesma mensagem é cifrada três vezes com chaves aleatórias distintas, confirmando que o texto cifrado depende inteiramente da chave. A propriedade de difusão descrita por **Shannon (1949)** em *Communication Theory of Secrecy Systems* garante que cada bit da chave influencia todos os bits da saída de forma não linear.

Resultado: os três textos cifrados são completamente diferentes entre si.

**Teste 10: Modos de Operação CBC vs GCM**

A mesma mensagem é cifrada com CBC e com GCM para comparar as saídas. O GCM, recomendado pelo **NIST SP 800-38D** (2007), gera adicionalmente uma tag de autenticação de 128 bits que o CBC não oferece nativamente. Segundo **Ferguson, Schneier e Kohno (2010)**, o GCM é preferível em sistemas que precisam garantir tanto confidencialidade quanto integridade.

Resultado: o CBC produz texto cifrado maior (com padding); o GCM cifra sem padding e gera tag de 128 bits.

**Teste 11: Derivação de Chave com PBKDF2-SHA256**

Uma senha humana é convertida em uma chave AES de 256 bits com 100.000 iterações de PBKDF2-HMAC-SHA256, e o tempo de derivação é medido. O **OWASP Password Storage Cheat Sheet** (2024) e o **NIST SP 800-63B** (2020) recomendam esse tipo de função para tornar ataques offline computacionalmente inviáveis.

Resultado: chave de 256 bits gerada com salt aleatório; o tempo de derivação limita o atacante a poucas dezenas de tentativas por segundo.

**Teste 12: Desempenho do AES-256 com Volumes Diferentes de Dados**

O tempo médio de cifragem AES-256-CBC é medido para volumes entre 100 bytes e 100 KB com 100 repetições por medição. Os resultados são comparáveis aos do Teste 4, mostrando que o AES tende a ser ligeiramente mais lento que o SHA-256 para volumes equivalentes, pois precisa processar e gravar blocos cifrados além de apenas lê-los. Conforme **Bernstein e Lange (2017)**, em hardware com AES-NI a diferença tende a diminuir significativamente.

Resultado: crescimento linear com o volume de dados, consistente com o comportamento observado no SHA-256.

## Como rodar no Jupyter Notebook

O arquivo `ponderada_criptografia.ipynb` pode ser aberto e executado no Jupyter Notebook disponível nos Autoestudos do módulo. O passo a passo é o seguinte:

**1. Abrir o ambiente**

Acesse o Jupyter Notebook pelo link disponibilizado nos Autoestudos. Após o ambiente carregar, clique em `Upload` no canto superior direito e selecione o arquivo `ponderada_criptografia.ipynb`.

**2. Instalar as dependências**

A primeira célula de código já inclui a instalação automática das bibliotecas `cryptography` e `pandas` via `pip`. Basta executar essa célula e aguardar antes de prosseguir. As bibliotecas `hashlib`, `hmac`, `secrets`, `time` e `os` já estão presentes na instalação padrão do Python.

**3. Executar as células**

Execute as células em ordem, de cima para baixo. Para executar uma célula, clique nela e pressione `Shift + Enter` ou use o botão de play na barra superior. Os Testes 9 a 12 reutilizam as funções `pkcs7_pad` e `pkcs7_unpad` definidas no Teste 8, por isso a ordem de execução importa a partir desse ponto.

**4. Interpretar os resultados**

Abaixo de cada célula de código há uma célula de texto com a explicação do resultado e o que ele significa em termos práticos. Para os testes de desempenho (Testes 4 e 12), os tempos absolutos vão variar conforme o hardware, mas o comportamento linear entre tamanho e tempo deve se manter em qualquer ambiente.

## Conclusão geral

Esta atividade deixou claro que SHA-256 e AES-256 são ferramentas complementares, cada uma projetada para resolver um problema diferente. O SHA-256 é uma função de mão única que transforma dados em uma impressão digital verificável por qualquer pessoa sem necessidade de segredo. O AES-256 é uma ferramenta de sigilo: cifra dados de forma reversível para quem possui a chave correta, tornando-os inacessíveis para todos os outros.

Os doze testes cobriram desde propriedades matemáticas fundamentais até aplicações diretas no ecossistema blockchain: encadeamento de blocos, Árvore de Merkle, autenticação de mensagens, derivação segura de chaves e comparação de modos de operação. Em todos os casos, os resultados empíricos confirmaram o que a teoria prevê. Como discutido por **Antonopoulos e Wood (2018)** em *Mastering Ethereum*, em sistemas blockchain maduros os dois algoritmos coexistem em camadas distintas: funções de hash para a cadeia em si, e criptografia simétrica para proteger dados sensíveis fora dela. Entender essa distinção é o primeiro passo para projetar qualquer componente de segurança no projeto do módulo.

## Referências

ANTONOPOULOS, A. M. *Mastering Bitcoin: Unlocking Digital Cryptocurrencies*. O'Reilly Media, 2014.

ANTONOPOULOS, A. M.; WOOD, G. *Mastering Ethereum: Building Smart Contracts and DApps*. O'Reilly Media, 2018.

BERNSTEIN, D. J.; LANGE, T. Post-quantum cryptography. *Nature*, v. 549, p. 188-194, 2017.

DAEMEN, J.; RIJMEN, V. *The Design of Rijndael: AES, the Advanced Encryption Standard*. Springer, 2002.

FERGUSON, N.; SCHNEIER, B.; KOHNO, T. *Cryptography Engineering: Design Principles and Practical Applications*. Wiley, 2010.

MERKLE, R. C. A digital signature based on a conventional encryption function. In: *Advances in Cryptology, CRYPTO 1987*. Springer, 1988. p. 369-378.

NAKAMOTO, S. Bitcoin: A Peer-to-Peer Electronic Cash System. 2008. Disponível em: https://bitcoin.org/bitcoin.pdf

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). *FIPS 180-4: Secure Hash Standard*. 2015.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). *FIPS 197: Advanced Encryption Standard*. 2001.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). *FIPS 198-1: The Keyed-Hash Message Authentication Code (HMAC)*. 2008.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). *SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*. 2007.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). *SP 800-63B: Digital Identity Guidelines, Authentication and Lifecycle Management*. 2020.

OWASP. *Password Storage Cheat Sheet*. 2024. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

PAAR, C.; PELZL, J. *Understanding Cryptography: A Textbook for Students and Practitioners*. Springer, 2010.

SCHNEIER, B. *Applied Cryptography: Protocols, Algorithms, and Source Code in C*. 2. ed. Wiley, 1996.

SHANNON, C. E. Communication theory of secrecy systems. *Bell System Technical Journal*, v. 28, n. 4, p. 656-715, 1949.
