# OpenMathReasoning-part9（OpenMathReasoning，第 9／13 個）

這個 repo 放：21 個檔案（`genselect-00005-of-00014.parquet` part00～part03～`tir-00011-of-00072.parquet` part00～part02）。

OpenMathReasoning 整份 49.53 GB，分成 13 個 repo，每個約 4 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 附解題過程的數學題 |
| 訓練步驟 | 文字 SFT |
| 規模 | 約 320 萬筆 |
| 用到的訓練框架 | verl-recipe |
| 授權 | CC BY 4.0 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `OpenMathReasoning/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[nvidia/OpenMathReasoning](https://huggingface.co/datasets/nvidia/OpenMathReasoning)，revision `d3d08664755704f422af97d43a7ff0ded4bd95df`，2026-12-18 下載，收錄 233 個檔案、49,525,383,450 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`OpenMathReasoning/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 10,992 | part1 |
| `data/additional_problems-00000-of-00001.parquet` | 26,105,718 | part1 |
| `data/cot-00000-of-00144.parquet` | 220,414,147 | part1:00-04 |
| `data/cot-00001-of-00144.parquet` | 221,998,437 | part1:00-04 |
| `data/cot-00002-of-00144.parquet` | 221,647,098 | part1:00-04 |
| `data/cot-00003-of-00144.parquet` | 222,820,474 | part1:00-04 |
| `data/cot-00004-of-00144.parquet` | 219,968,119 | part1:00-04 |
| `data/cot-00005-of-00144.parquet` | 221,131,152 | part1:00-04 |
| `data/cot-00006-of-00144.parquet` | 222,204,796 | part1:00-04 |
| `data/cot-00007-of-00144.parquet` | 221,268,578 | part1:00-04 |
| `data/cot-00008-of-00144.parquet` | 220,744,509 | part1:00-04 |
| `data/cot-00009-of-00144.parquet` | 219,921,373 | part1:00-04 |
| `data/cot-00010-of-00144.parquet` | 221,180,937 | part1:00-04 |
| `data/cot-00011-of-00144.parquet` | 220,512,727 | part1:00-04 |
| `data/cot-00012-of-00144.parquet` | 220,218,705 | part1:00-04 |
| `data/cot-00013-of-00144.parquet` | 220,316,648 | part1:00-04 |
| `data/cot-00014-of-00144.parquet` | 221,651,823 | part1:00-04 |
| `data/cot-00015-of-00144.parquet` | 221,463,205 | part1:00-04 |
| `data/cot-00016-of-00144.parquet` | 221,775,445 | part1:00-04 |
| `data/cot-00017-of-00144.parquet` | 221,799,886 | part1:00-04 |
| `data/cot-00018-of-00144.parquet` | 222,206,536 | part1:00-01,part2:02-04 |
| `data/cot-00019-of-00144.parquet` | 219,814,522 | part2:00-04 |
| `data/cot-00020-of-00144.parquet` | 222,891,123 | part2:00-04 |
| `data/cot-00021-of-00144.parquet` | 219,907,961 | part2:00-04 |
| `data/cot-00022-of-00144.parquet` | 221,761,655 | part2:00-04 |
| `data/cot-00023-of-00144.parquet` | 220,352,968 | part2:00-04 |
| `data/cot-00024-of-00144.parquet` | 221,082,471 | part2:00-04 |
| `data/cot-00025-of-00144.parquet` | 221,844,181 | part2:00-04 |
| `data/cot-00026-of-00144.parquet` | 220,846,067 | part2:00-04 |
| `data/cot-00027-of-00144.parquet` | 220,932,741 | part2:00-04 |
| `data/cot-00028-of-00144.parquet` | 221,296,922 | part2:00-04 |
| `data/cot-00029-of-00144.parquet` | 221,668,215 | part2:00-04 |
| `data/cot-00030-of-00144.parquet` | 220,293,194 | part2:00-04 |
| `data/cot-00031-of-00144.parquet` | 221,301,694 | part2:00-04 |
| `data/cot-00032-of-00144.parquet` | 222,326,330 | part2:00-04 |
| `data/cot-00033-of-00144.parquet` | 221,781,208 | part2:00-04 |
| `data/cot-00034-of-00144.parquet` | 221,528,458 | part2:00-04 |
| `data/cot-00035-of-00144.parquet` | 221,741,329 | part2:00-04 |
| `data/cot-00036-of-00144.parquet` | 221,144,463 | part2:00-04 |
| `data/cot-00037-of-00144.parquet` | 221,095,167 | part3:00-04 |
| `data/cot-00038-of-00144.parquet` | 220,726,377 | part3:00-04 |
| `data/cot-00039-of-00144.parquet` | 221,897,460 | part3:00-04 |
| `data/cot-00040-of-00144.parquet` | 220,890,195 | part3:00-04 |
| `data/cot-00041-of-00144.parquet` | 221,296,013 | part3:00-04 |
| `data/cot-00042-of-00144.parquet` | 221,545,671 | part3:00-04 |
| `data/cot-00043-of-00144.parquet` | 221,670,934 | part3:00-04 |
| `data/cot-00044-of-00144.parquet` | 221,280,949 | part3:00-04 |
| `data/cot-00045-of-00144.parquet` | 220,905,201 | part3:00-04 |
| `data/cot-00046-of-00144.parquet` | 221,950,060 | part3:00-04 |
| `data/cot-00047-of-00144.parquet` | 220,931,995 | part3:00-04 |
| `data/cot-00048-of-00144.parquet` | 222,098,892 | part3:00-04 |
| `data/cot-00049-of-00144.parquet` | 218,586,011 | part3:00-04 |
| `data/cot-00050-of-00144.parquet` | 221,774,989 | part3:00-04 |
| `data/cot-00051-of-00144.parquet` | 221,173,930 | part3:00-04 |
| `data/cot-00052-of-00144.parquet` | 221,261,367 | part3:00-04 |
| `data/cot-00053-of-00144.parquet` | 221,105,707 | part3:00-04 |
| `data/cot-00054-of-00144.parquet` | 220,085,776 | part3:00-04 |
| `data/cot-00055-of-00144.parquet` | 221,495,455 | part3:00-01,part4:02-04 |
| `data/cot-00056-of-00144.parquet` | 220,314,329 | part4:00-04 |
| `data/cot-00057-of-00144.parquet` | 220,936,171 | part4:00-04 |
| `data/cot-00058-of-00144.parquet` | 219,566,286 | part4:00-04 |
| `data/cot-00059-of-00144.parquet` | 220,241,158 | part4:00-04 |
| `data/cot-00060-of-00144.parquet` | 221,159,653 | part4:00-04 |
| `data/cot-00061-of-00144.parquet` | 221,703,893 | part4:00-04 |
| `data/cot-00062-of-00144.parquet` | 221,166,332 | part4:00-04 |
| `data/cot-00063-of-00144.parquet` | 221,432,740 | part4:00-04 |
| `data/cot-00064-of-00144.parquet` | 220,919,265 | part4:00-04 |
| `data/cot-00065-of-00144.parquet` | 221,201,973 | part4:00-04 |
| `data/cot-00066-of-00144.parquet` | 220,389,421 | part4:00-04 |
| `data/cot-00067-of-00144.parquet` | 220,164,391 | part4:00-04 |
| `data/cot-00068-of-00144.parquet` | 220,437,959 | part4:00-04 |
| `data/cot-00069-of-00144.parquet` | 220,634,510 | part4:00-04 |
| `data/cot-00070-of-00144.parquet` | 221,533,954 | part4:00-04 |
| `data/cot-00071-of-00144.parquet` | 221,438,093 | part4:00-04 |
| `data/cot-00072-of-00144.parquet` | 221,785,100 | part4:00-04 |
| `data/cot-00073-of-00144.parquet` | 220,968,179 | part4:00-04 |
| `data/cot-00074-of-00144.parquet` | 220,935,614 | part5:00-04 |
| `data/cot-00075-of-00144.parquet` | 220,470,686 | part5:00-04 |
| `data/cot-00076-of-00144.parquet` | 222,395,619 | part5:00-04 |
| `data/cot-00077-of-00144.parquet` | 220,261,195 | part5:00-04 |
| `data/cot-00078-of-00144.parquet` | 221,697,808 | part5:00-04 |
| `data/cot-00079-of-00144.parquet` | 221,309,828 | part5:00-04 |
| `data/cot-00080-of-00144.parquet` | 220,843,165 | part5:00-04 |
| `data/cot-00081-of-00144.parquet` | 220,210,814 | part5:00-04 |
| `data/cot-00082-of-00144.parquet` | 221,607,535 | part5:00-04 |
| `data/cot-00083-of-00144.parquet` | 222,276,200 | part5:00-04 |
| `data/cot-00084-of-00144.parquet` | 222,262,726 | part5:00-04 |
| `data/cot-00085-of-00144.parquet` | 221,555,537 | part5:00-04 |
| `data/cot-00086-of-00144.parquet` | 222,195,654 | part5:00-04 |
| `data/cot-00087-of-00144.parquet` | 221,413,837 | part5:00-04 |
| `data/cot-00088-of-00144.parquet` | 219,724,848 | part5:00-04 |
| `data/cot-00089-of-00144.parquet` | 220,476,202 | part5:00-04 |
| `data/cot-00090-of-00144.parquet` | 221,686,427 | part5:00-04 |
| `data/cot-00091-of-00144.parquet` | 221,000,130 | part5:00-04 |
| `data/cot-00092-of-00144.parquet` | 221,701,777 | part5:00-01,part6:02-04 |
| `data/cot-00093-of-00144.parquet` | 221,715,528 | part6:00-04 |
| `data/cot-00094-of-00144.parquet` | 223,680,243 | part6:00-04 |
| `data/cot-00095-of-00144.parquet` | 221,891,103 | part6:00-04 |
| `data/cot-00096-of-00144.parquet` | 220,721,867 | part6:00-04 |
| `data/cot-00097-of-00144.parquet` | 220,885,426 | part6:00-04 |
| `data/cot-00098-of-00144.parquet` | 221,765,071 | part6:00-04 |
| `data/cot-00099-of-00144.parquet` | 220,978,417 | part6:00-04 |
| `data/cot-00100-of-00144.parquet` | 220,868,949 | part6:00-04 |
| `data/cot-00101-of-00144.parquet` | 221,841,487 | part6:00-04 |
| `data/cot-00102-of-00144.parquet` | 220,657,922 | part6:00-04 |
| `data/cot-00103-of-00144.parquet` | 219,951,985 | part6:00-04 |
| `data/cot-00104-of-00144.parquet` | 222,683,283 | part6:00-04 |
| `data/cot-00105-of-00144.parquet` | 219,896,870 | part6:00-04 |
| `data/cot-00106-of-00144.parquet` | 221,015,629 | part6:00-04 |
| `data/cot-00107-of-00144.parquet` | 220,789,706 | part6:00-04 |
| `data/cot-00108-of-00144.parquet` | 223,641,257 | part6:00-04 |
| `data/cot-00109-of-00144.parquet` | 221,774,839 | part6:00-04 |
| `data/cot-00110-of-00144.parquet` | 220,479,044 | part6:00-04 |
| `data/cot-00111-of-00144.parquet` | 221,206,893 | part7:00-04 |
| `data/cot-00112-of-00144.parquet` | 220,927,126 | part7:00-04 |
| `data/cot-00113-of-00144.parquet` | 220,118,220 | part7:00-04 |
| `data/cot-00114-of-00144.parquet` | 220,941,307 | part7:00-04 |
| `data/cot-00115-of-00144.parquet` | 220,909,056 | part7:00-04 |
| `data/cot-00116-of-00144.parquet` | 221,414,109 | part7:00-04 |
| `data/cot-00117-of-00144.parquet` | 220,519,694 | part7:00-04 |
| `data/cot-00118-of-00144.parquet` | 221,353,511 | part7:00-04 |
| `data/cot-00119-of-00144.parquet` | 220,990,605 | part7:00-04 |
| `data/cot-00120-of-00144.parquet` | 223,013,734 | part7:00-04 |
| `data/cot-00121-of-00144.parquet` | 222,478,342 | part7:00-04 |
| `data/cot-00122-of-00144.parquet` | 220,581,548 | part7:00-04 |
| `data/cot-00123-of-00144.parquet` | 220,492,948 | part7:00-04 |
| `data/cot-00124-of-00144.parquet` | 222,705,746 | part7:00-04 |
| `data/cot-00125-of-00144.parquet` | 220,452,746 | part7:00-04 |
| `data/cot-00126-of-00144.parquet` | 222,196,534 | part7:00-04 |
| `data/cot-00127-of-00144.parquet` | 221,785,338 | part7:00-04 |
| `data/cot-00128-of-00144.parquet` | 220,679,183 | part7:00-04 |
| `data/cot-00129-of-00144.parquet` | 222,338,585 | part7:00-01,part8:02-04 |
| `data/cot-00130-of-00144.parquet` | 220,853,589 | part8:00-04 |
| `data/cot-00131-of-00144.parquet` | 219,730,659 | part8:00-04 |
| `data/cot-00132-of-00144.parquet` | 221,453,963 | part8:00-04 |
| `data/cot-00133-of-00144.parquet` | 221,370,678 | part8:00-04 |
| `data/cot-00134-of-00144.parquet` | 220,263,563 | part8:00-04 |
| `data/cot-00135-of-00144.parquet` | 221,070,807 | part8:00-04 |
| `data/cot-00136-of-00144.parquet` | 221,245,535 | part8:00-04 |
| `data/cot-00137-of-00144.parquet` | 219,825,176 | part8:00-04 |
| `data/cot-00138-of-00144.parquet` | 222,264,309 | part8:00-04 |
| `data/cot-00139-of-00144.parquet` | 221,098,918 | part8:00-04 |
| `data/cot-00140-of-00144.parquet` | 221,736,070 | part8:00-04 |
| `data/cot-00141-of-00144.parquet` | 222,064,858 | part8:00-04 |
| `data/cot-00142-of-00144.parquet` | 221,640,821 | part8:00-04 |
| `data/cot-00143-of-00144.parquet` | 222,493,292 | part8:00-04 |
| `data/genselect-00000-of-00014.parquet` | 172,378,482 | part8:00-03 |
| `data/genselect-00001-of-00014.parquet` | 172,904,172 | part8:00-03 |
| `data/genselect-00002-of-00014.parquet` | 172,700,034 | part8:00-03 |
| `data/genselect-00003-of-00014.parquet` | 172,268,051 | part8:00-03 |
| `data/genselect-00004-of-00014.parquet` | 173,703,019 | part8:00-03 |
| `data/genselect-00005-of-00014.parquet` | 172,690,257 | part9:00-03 |
| `data/genselect-00006-of-00014.parquet` | 173,266,587 | part9:00-03 |
| `data/genselect-00007-of-00014.parquet` | 172,831,794 | part9:00-03 |
| `data/genselect-00008-of-00014.parquet` | 172,530,659 | part9:00-03 |
| `data/genselect-00009-of-00014.parquet` | 173,080,933 | part9:00-03 |
| `data/genselect-00010-of-00014.parquet` | 173,287,712 | part9:00-03 |
| `data/genselect-00011-of-00014.parquet` | 172,737,998 | part9:00-03 |
| `data/genselect-00012-of-00014.parquet` | 172,859,265 | part9:00-03 |
| `data/genselect-00013-of-00014.parquet` | 173,600,983 | part9:00-03 |
| `data/tir-00000-of-00072.parquet` | 214,713,490 | part9:00-04 |
| `data/tir-00001-of-00072.parquet` | 214,338,827 | part9:00-04 |
| `data/tir-00002-of-00072.parquet` | 214,450,235 | part9:00-04 |
| `data/tir-00003-of-00072.parquet` | 215,390,195 | part9:00-04 |
| `data/tir-00004-of-00072.parquet` | 214,715,185 | part9:00-04 |
| `data/tir-00005-of-00072.parquet` | 214,838,622 | part9:00-04 |
| `data/tir-00006-of-00072.parquet` | 214,193,983 | part9:00-04 |
| `data/tir-00007-of-00072.parquet` | 214,949,950 | part9:00-04 |
| `data/tir-00008-of-00072.parquet` | 215,030,770 | part9:00-04 |
| `data/tir-00009-of-00072.parquet` | 214,297,568 | part9:00-04 |
| `data/tir-00010-of-00072.parquet` | 214,940,669 | part9:00-04 |
| `data/tir-00011-of-00072.parquet` | 215,555,126 | part9:00-02,part10:03-04 |
| `data/tir-00012-of-00072.parquet` | 215,061,389 | part10:00-04 |
| `data/tir-00013-of-00072.parquet` | 215,792,707 | part10:00-04 |
| `data/tir-00014-of-00072.parquet` | 214,410,671 | part10:00-04 |
| `data/tir-00015-of-00072.parquet` | 217,012,666 | part10:00-04 |
| `data/tir-00016-of-00072.parquet` | 216,166,729 | part10:00-04 |
| `data/tir-00017-of-00072.parquet` | 217,300,210 | part10:00-04 |
| `data/tir-00018-of-00072.parquet` | 216,710,224 | part10:00-04 |
| `data/tir-00019-of-00072.parquet` | 215,630,751 | part10:00-04 |
| `data/tir-00020-of-00072.parquet` | 216,114,284 | part10:00-04 |
| `data/tir-00021-of-00072.parquet` | 215,856,135 | part10:00-04 |
| `data/tir-00022-of-00072.parquet` | 217,340,142 | part10:00-04 |
| `data/tir-00023-of-00072.parquet` | 216,436,914 | part10:00-04 |
| `data/tir-00024-of-00072.parquet` | 217,006,180 | part10:00-04 |
| `data/tir-00025-of-00072.parquet` | 216,594,600 | part10:00-04 |
| `data/tir-00026-of-00072.parquet` | 217,479,961 | part10:00-04 |
| `data/tir-00027-of-00072.parquet` | 214,425,101 | part10:00-04 |
| `data/tir-00028-of-00072.parquet` | 204,815,789 | part10:00-03 |
| `data/tir-00029-of-00072.parquet` | 205,369,618 | part10:00-03 |
| `data/tir-00030-of-00072.parquet` | 204,698,625 | part10:00-02,part11:03 |
| `data/tir-00031-of-00072.parquet` | 204,758,192 | part11:00-03 |
| `data/tir-00032-of-00072.parquet` | 205,235,778 | part11:00-03 |
| `data/tir-00033-of-00072.parquet` | 203,215,351 | part11:00-03 |
| `data/tir-00034-of-00072.parquet` | 205,684,222 | part11:00-04 |
| `data/tir-00035-of-00072.parquet` | 204,394,435 | part11:00-03 |
| `data/tir-00036-of-00072.parquet` | 204,652,842 | part11:00-03 |
| `data/tir-00037-of-00072.parquet` | 204,057,324 | part11:00-03 |
| `data/tir-00038-of-00072.parquet` | 205,449,307 | part11:00-03 |
| `data/tir-00039-of-00072.parquet` | 205,176,645 | part11:00-03 |
| `data/tir-00040-of-00072.parquet` | 204,921,630 | part11:00-03 |
| `data/tir-00041-of-00072.parquet` | 205,647,703 | part11:00-04 |
| `data/tir-00042-of-00072.parquet` | 211,277,270 | part11:00-04 |
| `data/tir-00043-of-00072.parquet` | 211,702,940 | part11:00-04 |
| `data/tir-00044-of-00072.parquet` | 210,302,739 | part11:00-04 |
| `data/tir-00045-of-00072.parquet` | 211,018,902 | part11:00-04 |
| `data/tir-00046-of-00072.parquet` | 211,605,167 | part11:00-04 |
| `data/tir-00047-of-00072.parquet` | 211,266,571 | part11:00-04 |
| `data/tir-00048-of-00072.parquet` | 212,230,533 | part11:00-04 |
| `data/tir-00049-of-00072.parquet` | 210,978,972 | part11:00-04 |
| `data/tir-00050-of-00072.parquet` | 211,184,189 | part11:00-01,part12:02-04 |
| `data/tir-00051-of-00072.parquet` | 211,975,514 | part12:00-04 |
| `data/tir-00052-of-00072.parquet` | 210,558,567 | part12:00-04 |
| `data/tir-00053-of-00072.parquet` | 211,148,818 | part12:00-04 |
| `data/tir-00054-of-00072.parquet` | 211,744,661 | part12:00-04 |
| `data/tir-00055-of-00072.parquet` | 211,549,958 | part12:00-04 |
| `data/tir-00056-of-00072.parquet` | 210,807,751 | part12:00-04 |
| `data/tir-00057-of-00072.parquet` | 210,566,464 | part12:00-04 |
| `data/tir-00058-of-00072.parquet` | 210,927,895 | part12:00-04 |
| `data/tir-00059-of-00072.parquet` | 212,111,076 | part12:00-04 |
| `data/tir-00060-of-00072.parquet` | 210,301,709 | part12:00-04 |
| `data/tir-00061-of-00072.parquet` | 210,348,273 | part12:00-04 |
| `data/tir-00062-of-00072.parquet` | 210,315,144 | part12:00-04 |
| `data/tir-00063-of-00072.parquet` | 209,636,137 | part12:00-04 |
| `data/tir-00064-of-00072.parquet` | 210,555,309 | part12:00-04 |
| `data/tir-00065-of-00072.parquet` | 210,394,887 | part12:00-04 |
| `data/tir-00066-of-00072.parquet` | 210,430,020 | part12:00-04 |
| `data/tir-00067-of-00072.parquet` | 211,600,429 | part12:00-04 |
| `data/tir-00068-of-00072.parquet` | 209,847,592 | part12:00-04 |
| `data/tir-00069-of-00072.parquet` | 209,977,835 | part12:00-03,part13:04 |
| `data/tir-00070-of-00072.parquet` | 210,572,077 | part13:00-04 |
| `data/tir-00071-of-00072.parquet` | 201,432,715 | part13:00-03 |
| `results.png` | 218,591 | part13 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part1) | 21 個檔案（`README.md`～`cot-00018-of-00144.parquet` part00～part01） | 4.11 GB |
| [part2](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part2) | 19 個檔案（`cot-00018-of-00144.parquet` part02～part04～`cot-00036-of-00144.parquet` part00～part04） | 4.10 GB |
| [part3](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part3) | 19 個檔案（`cot-00037-of-00144.parquet` part00～part04～`cot-00055-of-00144.parquet` part00～part01） | 4.08 GB |
| [part4](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part4) | 19 個檔案（`cot-00055-of-00144.parquet` part02～part04～`cot-00073-of-00144.parquet` part00～part04） | 4.09 GB |
| [part5](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part5) | 19 個檔案（`cot-00074-of-00144.parquet` part00～part04～`cot-00092-of-00144.parquet` part00～part01） | 4.09 GB |
| [part6](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part6) | 19 個檔案（`cot-00092-of-00144.parquet` part02～part04～`cot-00110-of-00144.parquet` part00～part04） | 4.10 GB |
| [part7](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part7) | 19 個檔案（`cot-00111-of-00144.parquet` part00～part04～`cot-00129-of-00144.parquet` part00～part01） | 4.09 GB |
| [part8](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part8) | 20 個檔案（`cot-00129-of-00144.parquet` part02～part04～`genselect-00004-of-00014.parquet` part00～part03） | 4.08 GB |
| [part9](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part9) | 21 個檔案（`genselect-00005-of-00014.parquet` part00～part03～`tir-00011-of-00072.parquet` part00～part02） | 4.07 GB |
| [part10](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part10) | 20 個檔案（`tir-00011-of-00072.parquet` part03～part04～`tir-00030-of-00072.parquet` part00～part02） | 4.09 GB |
| [part11](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part11) | 21 個檔案（`tir-00030-of-00072.parquet` part03～`tir-00050-of-00072.parquet` part00～part01） | 4.10 GB |
| [part12](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part12) | 20 個檔案（`tir-00050-of-00072.parquet` part02～part04～`tir-00069-of-00072.parquet` part00～part03） | 4.11 GB |
| [part13](https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part13) | `tir-00069-of-00072.parquet` part04、`tir-00070-of-00072.parquet` part00～part04、`tir-00071-of-00072.parquet` part00～part03、`results.png` | 416.7 MB |

## 還原

全部 13 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 13); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/OpenMathReasoning-part$i.git; done
mkdir -p OpenMathReasoning-full
for i in $(seq 1 13); do cp -r OpenMathReasoning-part$i/OpenMathReasoning OpenMathReasoning-full/; done
cp OpenMathReasoning-part1/{MANIFEST.tsv,SHA256SUMS} OpenMathReasoning-full/
cd OpenMathReasoning-full
for p in $(find OpenMathReasoning -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `OpenMathReasoning/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./OpenMathReasoning")` 讀，或直接讀裡面的檔案。
