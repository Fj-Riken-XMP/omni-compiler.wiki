## tests/XMP/local-view/coarray/C

|元ソースファイル|API対応版ソースファイル|対応状況|備考|
|-------------|-------------------|-------|----|
| coarray_get_1dim.c | xmpAPI_coarray_get_1dim.c | ○ | |
| coarray_get_2dims.c | xmpAPI_coarray_get_2dims.c | ○ | 佐藤先生実施 |
| coarray_get_3dims.c | xmpAPI_coarray_get_3dims.c | ○ | | 
| coarray_get_4dims.c | xmpAPI_coarray_get_4dims.c | ○ | |
| coarray_local_get.c | xmpAPI_coarray_local_get.c | ○ | |
| coarray_local_overlap.c | xmpAPI_coarray_local_overlap.c | | |
| coarray_local_put.c | xmpAPI_coarray_local_put.c | ○ | 実行時にエラー(*1) |
| coarray_put_1dim.c | xmpAPI_coarray_put_1dim.c | ○ | |
| coarray_put_2dims.c | xmpAPI_coarray_put_2dims.c | ○ | 佐藤先生実施 |
| coarray_put_3dims.c | xmpAPI_coarray_put_3dims.c | ○ | |
| coarray_put_4dims.c | xmpAPI_coarray_put_4dims.c | ○ | |
| coarray_scalar.c | xmpAPI_coarray_scalar.c | | |
| coarray_scalar_mget.c | xmpAPI_coarray_scalar_mget.c | | |
| coarray_scalar_mget_2.c | xmpAPI_coarray_scalar_mget_2.c | | |
| coarray_scalar_mput.c | xmpAPI_coarray_scalar_mput.c | | |
| coarray_stride.c | xmpAPI_coarray_stride.c | | |
| coarray_translation.c | xmpAPI_coarray_translation.c | | |
| coarray_vector.c | xmpAPI_coarray_vector.c | | |

*1 エラーの原因について  
 実行するとimage番号0, 1の２回、値のputとチェックを行うが、常にimage番号0へのputを行うコードのため、image番号1の実行時にチェックで値が不一致になると思われる。

## tests/XMP/global-view/align/C

|元ソースファイル|API対応版ソースファイル|対応状況|備考|
|-------------|-------------------|-------|----|
| offset.c | xmpAPI_offset.c | | |
| scope.c | xmpAPI_scope.c | | |

## tests/XMP/global-view/bcast

## tests/XMP/global-view/gblock

## tests/XMP/global-view/gmove

## tests/XMP/global-view/loop

## tests/XMP/global-view/reduction

## tests/XMP/global-view/shadow-reflect
