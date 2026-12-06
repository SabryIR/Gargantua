# GARGANTUA

**Buraco negro supermassivo Kerr procedural — a = 0,995, M ≈ 2 × 10⁹ M☉**

Um renderizador WebGL2 em tempo real de um buraco negro Kerr quase extremo com disco de acreção visto "de lado", lentes gravitacionais e efeito Doppler-relativístico. Tudo é gerado no fragment shader — sem malhas, sem texturas, nenhum asset externo (além do three.js via CDN).

## O que você vê

- **Sombra elíptica** ligeiramente maior que o silhueta de Schwarzschild √3·M ≈ 1,73 M, alongada no eixo perpendicular ao spin pelo fator de Kerr quase-extremo — não é um círculo perfeito.
- **Anel de fótons**: um anel brilhante fino e contínuo, calculado analiticamente em ~r = 3M (nenhum pós-processo pode duplicá-lo ou embotá-lo).
- **Disco visto de lado, do ISCO até ~6 R_S** (≈ 2,7 M – 12 M): como o disco está no plano da tela, a luz vinda das faces próximas e distantes chega até você depois de passar por/ao redor da região de campo forte — *ambas as imagens são visíveis enroladas ao redor da sombra* — raios com múltiplas travessias geram arcos extras.
- **Beaming relativístico**: o lado próximo (aproximando-se) é mais brilhante e azulado; o lado distante (recedendo) é mais escuro e alavescado, via δ = 1/(γ(1 − β cos θ)).
- **Campo estelar lensado** amostrado ao longo de caminhos fotonicos curvados — arcos suaves, sem costuras ou rasgos.
- Pós-processo: tonemapping ACES (comprimido, nunca elevado acima do preto), granulado e aberração cromática limitados pela máscara da sombra — nada pode vazar para o núcleo escuro.

## Como executar

Sem build, sem instalação. É um único arquivo HTML:

```sh
# abra index.html em qualquer navegador atual (Chrome/Firefox/Edge/Safari 16+)
# ou, se o navegador recusar módulos de file://, sirva por HTTP:
python3 -m http.server 8080   # depois acesse http://localhost:8080
```

O primeiro carregamento precisa de internet: o three.js **r186** é obtido de `unpkg.com` pelo import map embutido.

## Controles

| Entrada | Ação |
|---|---|
| Arrastar / arrasta no toque | Orbitar ao redor do buraco negro |
| Rolar / pinçar | Aproximar/afastar (limitado — não é possível entrar dentro do anel de fótons) |
| `Espaço` | Alternar **AUTO-ORBIT** (movimento cinematográfico com dolly + roll; pausa enquanto você arrasta, retoma ao soltar) |
| `R` | Reiniciar câmera |
| `E` | Sortear uma nova semente — o céu é reorganizado de forma determinística |

### Sliders do painel

| Slider | Faixa | Padrão |
|---|---|---|
| SPIN a/M | 0 – 1 | **0,995** |
| DISK BRIGHT | 0,2 – 3 | 1,00 |
| FOV ° | 28 – 75 | 42° |
| EXPOSURE | 0,35 – 2,6 | 1,15 |

**QUALIDADE** (a marcha de fótons é o laço mais pesado por pixel):

| Nível | Passos da marcha | Escala | Objetivo |
|---|---|---|---|
| low | 60 | 0,55× | prévia rápida |
| **medium** *(padrão)* | 76 | 0,80× | ≥ 50 FPS @ 1080p em uma iGPU de notebook intermediária |
| high | 96 | 1,00× | resolução total, com saída antecipada quando o raio escapa ou r > FAR |

## Pipeline de renderização (tudo dentro de um único fragment shader)

| Passo | O que faz |
|---|---|
| `lensingPass` | Marcha de fótons + mapa de deflexão em espaço-tela; cada parâmetro vive num bloco `constants()` nomeado com seu significado físico (`DEFLECT_K`, `DRAG_K` para o cisalhamento de arrasto de referências Kerr, …) |
| `diskPass` | Emissão aditiva empilhada amostrada onde o caminho curvo cruza o plano equatorial (troca de sinal em z). Travessias próximas e distantes são acumuladas numa única passagem por construção. Turbulência cisalhada no referencial co-rotante do disco (~Kepleriana, ω ∝ √spin / r¹·⁵) |
| `proceduralEnvironment` | Campo estelar baseado em hash + nébula fBm embutidos, função apenas da *direção* ⇒ nítidos em qualquer posição de câmera; PRNG com semente (`uSeed`) |
| `photonRing` | Anel gaussiano analítico — calculado uma vez, não pode ser duplicado por outro render target |
| Pós-processo | Exposição → ACES → granulado + aberração cromática limitados pela máscara da sombra |

Unidades: **1 unidade = M = GM/c²**, portanto R_S = 2M em todo o código.

## Aproximações deliberadas (documentadas no próprio fonte)

- Lei de deflexão em espaço-tela, calibrada para reproduzir a deflexão relativística fraca α ≈ 4M/b para b ≈ 11M
- Radios do disco ancorados no ISCO (borda interna ~2,7 M para a = 0,995)
- Beaming com δ² em vez da intensidade completa δ⁴
- Campo estelar embutido em vez de um render target cúbico

Uma lista de verificação autocontida vive no comentário de cabeçalho do HTML e cobre: silhueta da sombra, nitidez do anel de fótons, imagens próximas + distantes do disco, direção do beaming, estrelas lensadas sem costuras e pureza do núcleo escuro.

## Requisitos

- Navegador com **WebGL2** (um aviso amigável explica perda de contexto / WebGL2 não suportado / falha ao carregar módulos)
- Módulos ES + import maps (qualquer navegador atual)
- Internet para o CDN do three.js no primeiro carregamento