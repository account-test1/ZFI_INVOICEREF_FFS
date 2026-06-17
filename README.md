# ZFI_INVOICEREF_FFS
ZFI_INVOICEREF_FFS
*******************************************************************************************
CONSTANTS:lc_v         TYPE char1     VALUE 'V',
            lc_sotypeffs TYPE zconst    VALUE 'SO_TYPE_FFS',
            lc_repid     TYPE repid     VALUE 'ZFI_INVOICEREF_FFS'.

  ASSIGN cvbrp TO FIELD-SYMBOL(<lfs_cvbrp>).
  IF <lfs_cvbrp> IS ASSIGNED.
    DATA(ls_vbrp) = VALUE #( cvbrp[ vbeln = <lfs_cvbrp>-vbeln  ] OPTIONAL ).
  ENDIF.

*Fetching FFS Order types from Sales order Header table
*with those entries maintained in Zconstants table
  SELECT COUNT(*)
  FROM vbak AS a
  INNER JOIN zconstants AS b
   ON a~vbeln = @ls_vbrp-aubel
   WHERE b~repid = @lc_repid
   AND b~const = @lc_sotypeffs
   AND b~value = a~auart.

  IF sy-subrc = 0.
* Checking Invoice Reference is empty, then setting as 'V'
    LOOP AT xaccit ASSIGNING FIELD-SYMBOL(<fs_xaccit>) ELSE UNASSIGN.
      IF <fs_xaccit> IS ASSIGNED.
        IF <fs_xaccit>-rebzg IS INITIAL.
          <fs_xaccit>-rebzg = lc_v.
        ENDIF.
      ENDIF.
    ENDLOOP.
  ENDIF.
