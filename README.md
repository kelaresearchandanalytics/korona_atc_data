
# Reseptilääkkeiden ostot ATC-luokituksen mukaisesti

> **Huom! Tämä GitHub-tietovarasto on arkistoitu 29.12.2026 eikä sitä
> enää päivitetä.** Ajantasainen aineisto on saatavilla osoitteesta
> <https://laaketieto.tietotarjotin.fi/reseptilaakkeet/>.

## Aineiston kuvaus

Sairausvakuutus maksaa korvausta niiden reseptilääkkeiden
kustannuksista, joille on vahvistettu korvattavuus ja kohtuullinen
tukkuhinta. Lisäksi korvataan lääkkeitä vastaavien valmisteiden
kustannuksia. Lääkkeitä vastaavia valmisteita ovat eräiden vaikeiden
sairauksien hoidossa käytettävät kliiniset ravintovalmisteet ja
pitkäaikaisen ihotaudin hoitoon käytettävät perusvoiteet.

Aineistosta on poistettu ne lääkeaineet, joita on yhtenä tai useampana
viikkona ostanut alle 10 henkilöä.

Aineistossa on mukana tarkastelujakson aikana ostettujen, apteekkien
välityksellä korvattujen lääkkeiden ja vastaavien valmisteiden tiedot
atc-luokan ja hyvinvointialueen mukaan viikkotasolla sisältäen seuraavat
muuttujat:

| CODE | NAME | DESCRIPTION | CLASS |
|:---|:---|:---|:---|
| ALUEKOODI | Alueen koodi | Koko Suomen koodi on 99. SHP-koodit Tilastokeskuksen koodiston mukaiset SHP-tieto perustuu lääkkeen ostajan asuinkuntaan, joka vuoden 2019 osalta perustuu vuoden lopun tietoon ja vuoden 2020 osalta uusimpaan saatavilla olevaan tietoon. | numeric |
| ALUENIMI_EN | Region name in English | Region name in English | character |
| ALUENIMI_FI | Alueen nimi suomeksi | Koko Suomi tai hyvinvointialueen nimi. HVA-nimet Tilastokeskuksen koodiston mukaiset HVA-tieto perustuu lääkkeen ostajan asuinkuntaan, joka vuoden 2019 osalta perustuu vuoden lopun tietoon ja vuoden 2023 osalta uusimpaan saatavilla olevaan tietoon. | character |
| ALUENIMI_SV | Region name in Swedish | Region name in Swedish | character |
| ATC_KOODI | ATC-luokan koodi | ATC-luokan koodi | character |
| ATC_SELITE_EN | ATC-luokan selite in English | ATC-luokan selite in English | character |
| ATC_SELITE_FI | ATC-luokan selite | ATC-luokan selite suomeksi | character |
| ATC_SELITE_SV | ATC-luokan selite på Svenska | ATC-luokan selite på Svenska | character |
| ATC_TASO | ATC-luokan taso | ATC-luokan taso. Taso 0 tarkoittaa kaikkia reseptitietoja. | numeric |
| UPDATED | Data päivitetty | Data päivitetty | character |
| VAR_KUSTANNUS | Kustannus (€) | Apteekkien välityksellä korvattujen, tarkastelujakson aikana ostettujen lääkkeiden kustannukset. Kustannuksella tarkoitetaan lääkkeen hinnasta ja apteekin toimitusmaksusta koostuvaa summaa, josta ei ole vielä vähennetty sairausvakuutuskorvausta | numeric |
| VAR_N_HENKILOT | Henkilöiden lukumäärä | Niiden henkilöiden lukumäärät, jotka ovat tarkastelujakson aikana ostaneet lääkkeitä. Nämä lääkeostot on joko korvattu apteekeissa tai niiden kustannukset ovat jääneet alle 50 euron omavastuun, jolloin ostot ovat vain kerryttäneet omavastuuta | integer |
| VAR_N_OSTOT | Ostojen lukumäärä | Ostolla tarkoitetaan yhdellä kertaa apteekista toimitettua tietyn lääkevalmisteen erää. Vuodeksi määrätty lääkevalmiste kirjautuu tilastoon yleensä useana ostona, koska potilas noutaa lääkkeensä tavallisesti kolmen kuukauden välein | integer |
| VIIKKO | Viikko | Vuoden viikko | numeric |
| VUOSI | Vuosi | Vuosi | numeric |

## Aineiston käyttäminen

Sovelluksen käyttämä aineisto on vapaasti käytettävissä [Nimeä 4.0
Kansainvälinen (CC BY
4.0)](https://creativecommons.org/licenses/by/4.0/deed.fi)-lisenssin
ehdoilla.

Klikkaa linkistä hiiren oikealla näppäimellä ja valitse “tallenna linkki
nimellä” ja anna tiedostopäätteeksi `csv`.

Itse data on pilkottu vuosittaisiin tiedostoihin

- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2019.csv" download="data_viikko_hva_2019.csv">data_viikko_hva_2019.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2020.csv" download="data_viikko_hva_2020.csv">data_viikko_hva_2020.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2021.csv" download="data_viikko_hva_2021.csv">data_viikko_hva_2021.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2022.csv" download="data_viikko_hva_2022.csv">data_viikko_hva_2022.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2023.csv" download="data_viikko_hva_2023.csv">data_viikko_hva_2023.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2024.csv" download="data_viikko_hva_2024.csv">data_viikko_hva_2024.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2025.csv" download="data_viikko_hva_2025.csv">data_viikko_hva_2025.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/data_viikko_hva_2026.csv" download="data_viikko_hva_2026.csv">data_viikko_hva_2026.csv</a>
- Lataa
  <a href="https://github.com/kelaresearchandanalytics/korona_atc_data/raw/master/metadata_viikko_hva.csv" download="metadata_viikko_hva.csv">metadata_viikko_hva.csv</a>

Aineistoa päivitettiin kerran viikossa keskiviikkoaamuisin. Tämä varasto
on arkistoitu, ja ajantasainen aineisto on saatavilla osoitteesta
<https://laaketieto.tietotarjotin.fi/reseptilaakkeet/>.

## Käyttöesimerkki R-kielellä

Alla oleva esimerkki lukee tiedostot työhakemistosta, johon tämä varasto
on kloonattu (tai ladatut tiedostot tallennettu).

**Datojen lataaminen**

``` r
data_files <- sort(list.files(pattern = "^data_viikko_hva_[0-9]{4}\\.csv$"))
df <- bind_rows(lapply(data_files, readr::read_csv2))
head(df)
#> # A tibble: 6 × 15
#>   VUOSI VIIKKO VAR_KUSTANNUS VAR_N_OSTOT VAR_N_HENKILOT ATC_KOODI ATC_SELITE_FI 
#>   <dbl>  <dbl>         <dbl>       <dbl>          <dbl> <chr>     <chr>         
#> 1  2019     51       371143.        1884           1829 B         (B) Veritauti…
#> 2  2019     51       212393.       14124           9154 C         (C) Sydän- ja…
#> 3  2019     51        26978.         877            758 D         (D) Ihotautil…
#> 4  2019     51        74725.        1560           1470 G         (G) Sukupuoli…
#> 5  2019     51        52242.        1608           1460 H         (H) Systeemis…
#> 6  2019     51        36147.        1567           1498 J         (J) Systeemis…
#> # ℹ 8 more variables: ATC_SELITE_SV <chr>, ATC_SELITE_EN <chr>,
#> #   ALUEKOODI <dbl>, ATC_TASO <dbl>, ALUENIMI_FI <chr>, ALUENIMI_SV <chr>,
#> #   ALUENIMI_EN <chr>, UPDATED <dttm>
```

``` r
meta <- readr::read_csv2("metadata_viikko_hva.csv")
head(meta)
#> # A tibble: 6 × 6
#>   CODE          VALUES               CLASS NAME  DESCRIPTION UPDATED            
#>   <chr>         <chr>                <chr> <chr> <chr>       <dttm>             
#> 1 ATC_SELITE_EN (G02C) Other gyneco… char… ATC-… ATC-luokan… 2026-11-11 11:17:46
#> 2 ATC_SELITE_EN (G03B) Androgens     char… ATC-… ATC-luokan… 2026-11-11 11:17:46
#> 3 ATC_SELITE_EN (G03C) Estrogens     char… ATC-… ATC-luokan… 2026-11-11 11:17:46
#> 4 ATC_SELITE_EN (G03D) Progestogens  char… ATC-… ATC-luokan… 2026-11-11 11:17:46
#> 5 ATC_SELITE_EN (G03F) Progestogens… char… ATC-… ATC-luokan… 2026-11-11 11:17:46
#> 6 ATC_SELITE_EN (G03G) Gonadotrophi… char… ATC-… ATC-luokan… 2026-11-11 11:17:46
```

**Viivakuvio ATC-luokasta `R`**

``` r
library(ggplot2)
library(dplyr)
options(scipen = 999)
dat <- df %>% 
  filter(ALUEKOODI == 99,
         ATC_KOODI == "R") %>% 
  tidyr::pivot_longer(names_to = "muuttuja", 
                      values_to = "arvo", 
                      cols = starts_with("VAR_")) %>% 
  left_join(meta, by = c("muuttuja" = "CODE")) %>% 
  setNames(tolower(names(.)))

ggplot(dat, aes(x = viikko, y = arvo, color = factor(vuosi))) +
  geom_line() +
  geom_point(size = 2, alpha = .7) +
  facet_wrap(~name , scales = "free", ncol = 1) +
  scale_x_continuous(breaks = 1:max(dat$viikko)) +
        labs(fill = NULL, 
             color = NULL, 
             y = NULL,
             title = unique(dat$atc_selite_fi),
             x = "Viikko") +
        theme_light() +
        theme(legend.position = "top", 
              panel.grid.minor = element_blank()) +
        scale_y_continuous(labels = function(x) format(x, big.mark = " ",
                                                       scientific = FALSE),
                           limits = c(0,NA))
```

![](README-fig-atc-r-1.png)<!-- -->

**Kartta hyvinvointialueittaisista ostomääristä viimeisimmältä viikolta
ATC-luokassa `R`**

``` r
library(geofi)
viimeisin_vuosi <- max(df$VUOSI, na.rm = TRUE)
viimeisin_viikko <- max(df$VIIKKO[df$VUOSI == viimeisin_vuosi], na.rm = TRUE)

dat <- df %>% 
  filter(ALUEKOODI != 99,
         VUOSI == viimeisin_vuosi,
         VIIKKO == viimeisin_viikko,
         ATC_KOODI == "R") %>% 
  select(-VAR_N_OSTOT, -VAR_N_HENKILOT, -UPDATED)

# Haetaan kuntadata ja aggregoidaan se hyvinvointialuetasolle
muni <- get_municipalities()
shp <- muni %>% 
  group_by(hyvinvointialue_code) %>% 
  summarise()

mapd <- left_join(shp, dat, by = c("hyvinvointialue_code" = "ALUEKOODI")) %>% 
  setNames(tolower(names(.)))

ggplot(mapd, aes(fill = var_kustannus, label = paste0(aluenimi_fi, "\n", var_kustannus))) +
  geom_sf(color = alpha("white", 1/3)) +
  scale_fill_viridis_b() +
  theme_minimal() +
  geom_sf_label(size = 3, color = "white", alpha = .7) +
  theme(axis.text = element_blank(),
        axis.title = element_blank(),
        panel.grid = element_blank()) +
  labs(title = sprintf(
         "ATC-luokan R (Hengityselinten sairauksien lääkkeet) kustannukset hyvinvointialueittain vuonna %s, viikko %s",
         viimeisin_vuosi, viimeisin_viikko
       ),
       fill = "€")
```

![](README-fig-kartta-r-1.png)<!-- -->
