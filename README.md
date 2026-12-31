# Воспроизводимые исследования в биологии
## Репозиторий по "Реакция Eulimnogammarus verrucosus" из статьи Jakob, L., Vereshchagina, K.P., Tillmann, A. et al. Thermal reaction norms of key metabolic enzymes reflect divergent physiological and behavioral adaptations of closely related amphipod species. Sci Rep 11, 4562 (2021). https://doi.org/10.1038/s41598-021-83748-2
### Выполнил: Суслов Павел магистратура 1 курс 

В этом репозитории будет находиться анализ статьи _https://doi.org/10.1038/s41598-021-83748-2_ «Реакция байкальских (и прибайкальских) амфипод на постепенное повышение температуры (LT1024 / B24h)», а конкретно реакцию _Eulimnogammarus verrucosus_

_Eulimnogammarus verrucosus_ — эндемичный вид бокоплавов озера Байкал. Впервые вид был описан Герстфельдом в 1858 году как Gammarus verrucosus, в 1874 году Б. И. Дыбовским перенесён в род Eulimnogammarus.

Мелководный вид. Населяет каменистую литораль открытого побережья Байкала. Предпочитаемые температуры 5- 13℃. Фитофаг. Размножаются в зимне-осенний период и по видимому, дает только одно поколение в год. Половой зрелости достигает на втором году жизни.

## Ход работы
Для анализа статьи мы запускаем удаленный сервер используя программу **PuTTy**

Чтобы подключиться к удаленному серверу надо правильно настроить параметры для корректного подключения. В Hostname набираем имя сервера, так же заполняем нужный порт, выбираем тип подключения SSH.
Данные для подключения можно сохранить, чтобы не вводить их еще раз, для Saved Sessions вводим любое имя и нажимаем кнопку «save», при следующем использовании приложения можно будет просто выбрать сохранение имя и нажать «load».

<img width="457" height="444" alt="image" src="https://github.com/user-attachments/assets/2840ded7-3687-471d-bd86-3da8850c564b" />

После того как мы подключились к серверу мы должны придумать логин и пароль (пароль не отображается визуально в целях безопасности).

Далее мы скачиваем данные используя команду:
```
nano accessions.txt
```

Вводим данные:
SRR8205837
SRR8205838
SRR8205919
SRR8205920
SRR8205928
SRR8206022
SRR8206023

<img width="974" height="515" alt="image" src="https://github.com/user-attachments/assets/bcfa8054-6e77-49ac-a363-3bb44c09cf6b" />

Дальше ввести это команду и нажать enter: 
```
for acc in $(cat accessions.txt); do fasterq-dump -A --threads 2 --progress "$acc"; done
```
Пока что на этом этапе оставляем загрузку данных на сервере, и переходим в другую программу **Rstudio** предварительно установив **R** и **Rstudio**

### Данные из выбранной статьи надо проверить их качество, это можно сделать с помощью следующего скрипта:
```
library(openxlsx)
setwd("") #Сюда надо написать путь папки в которой вы работаете
test_table <- read.xlsx("Test_table.xlsx")
hist(test_table$`CS.activity/COX.activity`)
mean(test_table$`CS.activity/COX.activity`)
median(test_table$`CS.activity/COX.activity`)
mean(test_table$`GDH.activity/CS.activity`)
median(test_table$`GDH.activity/CS.activity`)
mean(test_table$`HADH.activity/CS.activity`, na.rm=TRUE)
median(test_table$`HADH.activity/CS.activity`, na.rm=TRUE)
mean(test_table$`LDH.activity/CS.activity`, na.rm=TRUE)
median(test_table$`LDH.activity/CS.activity`, na.rm=TRUE)
mean(test_table$`PK.activity/CS.activity`, na.rm=TRUE)
median(test_table$`PK.activity/CS.activity`, na.rm=TRUE)
mean(test_table$`HADH.activity/PK.activity`, na.rm=TRUE)
median(test_table$`HADH.activity/PK.activity`, na.rm=TRUE)
mean(test_table$`HADH.activity/LDH.activity`, na.rm=TRUE)
median(test_table$`HADH.activity/LDH.activity`, na.rm=TRUE)

shapiro.test(test_table$`CS.activity/COX.activity`)
wilcox.test(test_table$`CS.activity/COX.activity`)
```
(Скрипт можно оптимизировать, сократив повторение)

<img width="974" height="600" alt="image" src="https://github.com/user-attachments/assets/a773166b-b594-4ac2-a2c9-60763b316e82" />

<img width="974" height="268" alt="image" src="https://github.com/user-attachments/assets/6ba57dcc-c6f6-4f61-bb11-d21ab475a276" />

<img width="870" height="316" alt="image" src="https://github.com/user-attachments/assets/d025e642-f443-417a-94e5-56988dbdb09f" />

<img width="974" height="147" alt="image" src="https://github.com/user-attachments/assets/24302fb0-7612-4726-a146-cb034b9b1b36" />

<img width="828" height="228" alt="image" src="https://github.com/user-attachments/assets/0ebc216c-7f17-43ce-af5f-63e1d0ce6f96" />

### Построение графиков в R

Так же можно скачать дополнительные материалы к статье и попробывать воспроизвести часть рисунков. 

Для построения графиков в **R** можно использовать такой скрипт:

```
library(openxlsx)
library(ggplot2)
library(ggpubr)

setwd()

Jakob <- read.xlsx("Test_table.xlsx")

ggplot(Jakob,
       aes(x=factor(`Incubation.temperature.(°C)`), y=`GDH.activity/CS.activity`)) +
  geom_boxplot() + #рисуем боксплот
  geom_pwc(method="wilcox_test", label = "{p.adj}, {p.adj.signif}",
           p.adjust.method = "holm", ref.group = 1) #добавляем статистику

Jakob <- read.xlsx("Test_table.xlsx")
y_col <- "CS.activity/COX.activity"

if (!y_col %in% names(Jakob)) {
  y_alt <- gsub("/", ".", y_col, fixed = TRUE)
  if (y_alt %in% names(Jakob)) {
    message("Столбец найден как: ", y_alt)
    y_col <- y_alt
  } else {
    stop("Столбец '", y_col, "' не найден. Доступные столбцы:\n",
         paste(names(Jakob), collapse = ", "))
  }
}

# 2. Фактор температуры
Jakob$Temp <- factor(Jakob$`Incubation.temperature.(°C)`)

# 3. График
p <- ggplot(Jakob,
            aes(x = Temp,
                y = .data[[y_col]],
                fill = Temp,
                color = Temp)) +
  geom_boxplot(width = 0.6,
               alpha = 0.75,
               outlier.shape = NA,
               color = "#333333",
               linewidth = 0.5) +
  geom_jitter(width = 0.12,
              alpha = 0.65,
              size = 2.2,
              show.legend = FALSE) +
  stat_summary(fun = mean,
               geom = "point",
               shape = 23,
               size = 3,
               fill = "white",
               color = "black",
               show.legend = FALSE) +
  geom_pwc(method = "wilcox_test",
           label = "{p.adj}, {p.adj.signif}",
           p.adjust.method = "holm",
           ref.group = 1) +
  scale_fill_brewer(palette = "Set2") +
  scale_color_brewer(palette = "Set2") +
  labs(title = paste0("Распределение показателя: ", y_col),
       subtitle = "Точки — отдельные наблюдения; ромб — среднее",
       x = "Температура инкубации, °C",
       y = y_col) +
  theme_bw(base_size = 14) +
  theme(
    panel.grid.major.x = element_blank(),
    panel.grid.minor = element_blank(),
    legend.position = "none",
    plot.title = element_text(face = "bold", hjust = 0.5),
    plot.subtitle = element_text(hjust = 0.5),
    axis.title = element_text(face = "bold"),
    axis.text = element_text(color = "black")
  )

print(p)
```
В результате работы данного скрипта мы получим такие красивые графики:
<img width="974" height="617" alt="image" src="https://github.com/user-attachments/assets/3416279e-4d80-4bdb-9794-ca0dba44085c" />

 «Распределение показателя: CS.activity/COX.activity».
Ось Y: CS.activity/COX.activity, диапазон примерно от 0.2 до 2.2 (отметки 0.5, 1.0, 1.5, 2.0).
Распределения по температурам:
6 °C (бирюзовый): самый широкий разброс и максимальное среднее (~0.93), медиана ~0.84; точки от ~0.43 до ~1.46.
9.2 °C (оранжевый): почти «плоская» линия около 0.5 — очень маленький разброс (~0.48–0.55).
12.4 °C (серо-голубой): наименьшие значения, медиана/среднее ~0.42, разброс ~0.3–0.56.
15.6 °C (розовый): медиана ~0.67, среднее ~0.71, разброс от ~0.3 до ~1.05.
18.8 °C (салатовый): медиана ~0.43, среднее ~0.48, разброс ~0.23–0.76.
23.6 °C (жёлтый): медиана ~0.58, среднее ~0.60, разброс ~0.43–0.90.
Тренд: чёткой монотонной зависимости от температуры нет — значения колеблются в районе 0.4–0.9; самые высокие средние и разброс наблюдаются при 6 °C.

Статистика (относительно 6 °C): все сравнения незначимы (ns):
6 vs 9.2: p≈0.452
6 vs 12.4: p≈0.260
6 vs 15.6: p≈0.690
6 vs 18.8: p≈0.260
6 vs 23.6: p≈0.658


<img width="974" height="608" alt="image" src="https://github.com/user-attachments/assets/108e815a-5729-4f44-87ac-969ed23b11a0" />

«Распределение показателя: GDH.activity/CS.activity».
Ось Y: GDH.activity/CS.activity, диапазон примерно от 1 до 8 (шкала с отметками 2.5, 5.0, 7.5).
Распределения по температурам:
6 °C (бирюзовый): низкие значения, медиана и среднее около 2.1 / 2.0, разброс ~1.2–2.8.
9.2 °C (оранжевый): очень компактная группа, медиана и среднее около 2.8–2.9.
12.4 °C (серо-голубой): компактная группа, медиана/среднее около 2.7–2.8, один выброс выше (~3.5).
15.6 °C (розовый): широкий разброс, медиана ~3.1, среднее ~3.0, точки от ~1.4 до ~4.8.
18.8 °C (салатовый): компактная группа, медиана/среднее около 3.2, разброс до ~4.2.
23.6 °C (жёлтый): самые высокие значения, медиана ~4.0, среднее ~4.3, разброс ~3.3–5.0, с одним высоким выбросом на уровне ~6.8.
Тренд: выраженная тенденция к росту показателя с повышением температуры: от ~2 при 6 °C до ~4.3 при 23.6 °C.

Статистика (относительно 6 °C):
6 vs 9.2: p≈0.095, ns
6 vs 12.4: p≈0.190, ns
6 vs 15.6: p≈0.222, ns
6 vs 18.8: p≈0.0216, * (значимо)
6 vs 23.6: p≈0.0216, * (значимо)

<img width="864" height="552" alt="image" src="https://github.com/user-attachments/assets/9549fb2e-d08f-4588-b1b1-4eb9f30f8764" />

Распределения по температурам
6 °C (бирюзовый): самые низкие значения. Медиана и среднее около 0.85, разброс примерно 0.45–1.2.
9.2 °C (оранжевый): компактная группа, медиана и среднее около 1.5, разброс ~1.35–1.85.
12.4 °C (серо-голубой): очень узкий ящик, медиана и среднее около 1.7–1.75, с одним наблюдением выше (~2.45).
15.6 °C (розовый): максимальные медиана (~2.05) и среднее (~2.25), самый широкий разброс — от ~1.6 до ~3.25.
18.8 °C (салатовый): медиана около 2.0, среднее около 1.95, разброс ~1.45–2.4.
23.6 °C (жёлтый): небольшое снижение: медиана около 1.55, среднее около 1.65, разброс ~0.95–2.6.
Динамика и статистика
Тренд: активность CS быстро растёт при нагревании от 6 °C до 15.6 °C (примерно в 2.4 раза по медиане), после чего выходит на плато / слегка снижается при 18.8 и 23.6 °C.

Статистические сравнения: скобки сверху показывают попарные сравнения каждой температуры с базовой группой 6 °C. Все различия статистически значимы (*, p<0.05):
6 vs 9.2: p≈0.0317p≈0.0317, *
6 vs 12.4: p≈0.0317, *
6 vs 15.6: p≈0.0317, *
6 vs 18.8: p≈0.0216, *
6 vs 23.6: p≈0.0317, *

### Выравнивание чтений на референс: рачки, Eve.

К этому времени скорее всего уже необходимые данные загрузились на удаленный сервер, поэтому можно приступить к выравниванию данной последовательности, для этого надо использовать команды в **PuTTY**
```
# download reference / скачиваем референс
wget https://ftp.ncbi.nlm.nih.gov/geo/series/GSE129nnn/GSE129069/suppl/GSE129069_EveBCdTP1_ani.fasta.gz
gunzip GSE129069_EveBCdTP1_ani.fasta.gz
# export path to program / прописываем путь к программе
export PATH=$PATH:/media/secondary/apps/trinityrnaseq-v2.14.0/util/
## prepare reference for salmon
align_and_estimate_abundance.pl --transcripts GSE129069_EveBCdTP1_ani.fasta --est_method salmon
--trinity_mode --prep_reference
# download samples file / скачиваем таблицу образцов
wget https://raw.githubusercontent.com/drozdovapb/Reproducible_research/refs/heads/main/Data/Eve_samples.txt
## map with salmon / выравнивание с помощью salmon
align_and_estimate_abundance.pl --transcripts GSE129069_EveBCdTP1_ani.fasta --seqType fq
--samples_file Eve_samples.txt --est_method salmon --trinity_mode --output_dir . --thread_count 2
--SS_lib_type FR
```

Получаем файл Eve.isoform.counts.matrix

### Анализ дифференциальной экспрессии в R

Есть способ облегчить работу с программой **PuTTY**, для этого потребуется скачать программу **Filezilla**

В данной программе так же можно подключить к удаленному серверу используя те же настройки

Подключившись мы можем смотреть содержимое сервера и скачивать нужные файлы, так мы скачиваем файл под названием *"Eve.isoforms.counts.matrix"*, полученный в ходе выполнения выравнивания чтения.
Этот файл мы сохраняем в рабочую папку, и дальше мы вновь запускаем программу **Rstudio**, в ней мы воспользовались данным скриптом:
```
install.packages("BiocManager")
BiocManager::install("EnhancedVolcano")
BiocManager::install("DESeq2")

count_table <- read.table("Eve.isoform.counts.matrix")
count_table <- round(count_table)
sample_table <- data.frame(
  conditions = c(rep("control", 3), rep("heat shock", 4))
)

library(DESeq2)
ddsFullCountTable <- DESeqDataSetFromMatrix(
  countData = count_table, colData = sample_table, design = ~ conditions)
dds <- DESeq(ddsFullCountTable)
res <- results(dds)

library(EnhancedVolcano)
EnhancedVolcano(res, lab = rownames(res),
                x = 'log2FoldChange', y = 'pvalue',
                pCutoff=0.05, pCutoffCol = 'padj', FCcutoff = 1,
                title="Large Title", subtitle="Subtitle",
                col = c("grey30", "grey30", "grey30", "red2"),
                xlab="", ylab = bquote(~-Log[10] ~ italic(p)),
                caption="", selectLab = "", legendPosition = 'none')

DEGs <- res[abs(res$log2FoldChange) > 2 & res$padj < 0.05 & complete.cases(res$padj), ]
DEGs <- DEGs[order(DEGs$log2FoldChange), ]
DEGs$Transcript <- row.names(DEGs)

library(openxlsx)
write.xlsx(x = DEGs, file = "DEGs_amphipods.xlsx")
```
В результате мы получаем такой граффик:
<img width="866" height="550" alt="image" src="https://github.com/user-attachments/assets/020b2b61-1253-4a5a-9745-99451db5b8a6" />

Оси:
X-ось (без подписи): эффект изменения, обычно log2(Fold Change). Диапазон примерно от −13 до +10. Отрицательные значения — снижение экспрессии, положительные — повышение при heat shock.
Y-ось −Log10p: статистическая значимость (−log10 от p-value / adjusted p-value). Шкала от 0 до 150+ (чем выше точка, тем меньше p-value и выше значимость).

Пороговые линии (пунктир):
Две вертикальные примерно на x≈−1 и x≈+1 — порог по кратности изменения (обычно ∣log2FC∣>1, т.е. изменение минимум в 2 раза).
Одна горизонтальная внизу около y≈1.3 — порог значимости (−log10(0.05)≈1.3, т.е. p<0.05).

Точки (гены/изоформы):
Серые точки — незначимые: либо не прошли порог по значимости (ниже горизонтальной линии), либо лежат между вертикальными линиями (слишком маленькое изменение).
Красные точки — значимые: одновременно выше горизонтального порога и за пределами вертикальных линий. Красным покрашены и повышающиеся, и понижающиеся изоформы (единый цвет для обеих сторон).

Так же мы получаем Exele file: [DEGs_amphipods.xlsx](https://github.com/user-attachments/files/36956132/DEGs_amphipods.xlsx)
				
<img width="584" height="1158" alt="image" src="https://github.com/user-attachments/assets/7bcaf65f-e400-4c94-b33d-408efed9475a" />

Ключевая особенность E. verrucosus — активности почти всех исследованных метаболических ферментов (CS, COX, GDH, HADH, PK) линейно растут с температурой только до ~15 °C, после чего выходят на плато. Это резко контрастирует с эвритермными видами (E. cyaneus и G. lacustris), у которых активности продолжают экспоненциально расти на протяжении всего эксперимента (до 23.6 °C).

Исключение — лактатдегидрогеназа (LDH): её активность продолжала расти и при более высоких температурах, что указывает на активацию анаэробного гликолиза в условиях теплового стресса.

Синхронность с общим метаболизмом: «выход на плато» ферментативных активностей совпадает с аналогичным плато в интенсивности рутинного метаболизма (routine metabolic rate) у E. verrucosus при 15 °C. Это указывает на сильную обратную регуляцию активностей ферментов на уровне целого организма.

Критические температуры: Верхняя критическая температура (Tc) для взрослых особей E. verrucosus составляет 14–15 °C, что значительно ниже, чем у E. cyaneus и G. lacustris (23–25 °C). Вентиляция ограничивается еще раньше, при 10–11 °C.

Рост GDH/CS: Соотношение глутаматдегидрогеназы (GDH, маркер катаболизма белков) к цитратсинтазе (CS, маркер аэробной мощности) значимо увеличивается с температурой. Это означает, что при тепловом стрессе E. verrucosus начинает активнее использовать белки как энергетическое топливо.

Рост LDH/CS: Соотношение лактатдегидрогеназы к цитратсинтазе также растет, что подтверждает сдвиг от аэробного метаболизма к анаэробному гликолизу

Стенотермный E. verrucosus демонстрирует ограниченную термическую пластичность метаболизма: ферментативные способности перестают расти после ~15 °C, что совпадает с его критической температурой (14–15 °C) и отражает адаптацию к узкому термическому окну литорали Байкала. «Ранний» выход ферментативных активностей на плато — это не просто пассивное ограничение, а адаптивный механизм, позволяющий поддерживать эффективный метаболизм в узком диапазоне температур, характерном для его экологической ниши. Ограниченная термотолерантность и неспособность к термической компенсации на уровне транскриптома делают E. verrucosus особенно уязвимым к потеплению климата и повышению летних температур в Байкале.

# Спасибо за прочтение!!!
<img width="1408" height="2048" alt="image (1)" src="https://github.com/user-attachments/assets/f8804291-36a9-42f9-a080-6a65c0b54248" />
