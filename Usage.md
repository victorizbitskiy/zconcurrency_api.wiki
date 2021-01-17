An example of using `ABAP Concurrency API` can be viewed in the report **ZCONCURRENCY_API_EXAMPLE**.

In short, it looks like this (Abap 7.4):

```abap
    DATA: lo_result TYPE REF TO lcl_result.

*   Create collection of tasks
    DATA(lo_tasks) = NEW zcl_capi_collection( ).

    DO 5 TIMES.
      DATA(lo_task) = NEW lcl_task(
                                    NEW lcl_context(
                                                     VALUE lcl_context=>ty_params( param = sy-index )
                                                     )
                                    ).
      lo_tasks->zif_capi_collection~add( lo_task ).
    ENDDO.

    DATA(lo_message_handler) = NEW zcl_capi_message_handler( ).
    DATA(lo_executor) = NEW zcl_capi_executor_service( iv_server_group             = 'parallel_generators'
                                                       iv_max_no_of_tasks          = 5
                                                       iv_no_resubmission_on_error = abap_false
                                                       io_capi_message_handler     = lo_message_handler ).
*   Main method
    DATA(lo_results) = lo_executor->zif_capi_executor_service~invoke_all( lo_tasks ).
    DATA(lo_results_iterator) = lo_results->get_iterator( ).

    WHILE lo_results_iterator->has_next( ) = abap_true.
      lo_result ?= lo_results_iterator->next( ).
      DATA(lv_result) = lo_result->get( ).
      WRITE: / lv_result.
    ENDWHILE.

```
or (Abap 7.00):

```abap
 DATA: lo_tasks            TYPE REF TO zcl_capi_collection,
       lo_task             TYPE REF TO lcl_task,
       lo_context          TYPE REF TO lcl_context,
       ls_params           TYPE lcl_context=>mty_params,
       lo_executor         TYPE REF TO zcl_capi_executor_service,
       lo_message_handler  TYPE REF TO zcl_capi_message_handler,
       lo_results          TYPE REF TO zif_capi_collection,
       lo_results_iterator TYPE REF TO zif_capi_iterator,
       lo_result           TYPE REF TO lcl_result,
       lv_result           TYPE char20.

*   Create collection of tasks
    CREATE OBJECT lo_tasks.

    DO 5 TIMES.
      ls_params-param = sy-index.

*     Optional object. It contains task parameters
      CREATE OBJECT lo_context
        EXPORTING
          is_params = ls_params.

      CREATE OBJECT lo_task
        EXPORTING
          io_context = lo_context.

      lo_tasks->zif_capi_collection~add( lo_task ).
    ENDDO.

    CREATE OBJECT lo_message_handler.

    CREATE OBJECT lo_executor
      EXPORTING
        iv_server_group             = 'parallel_generators'
        iv_max_no_of_tasks          = 2
        iv_no_resubmission_on_error = abap_false
        io_capi_message_handler     = lo_message_handler.

*   Main method
    lo_results = lo_executor->zif_capi_executor_service~invoke_all( lo_tasks ).

    lo_results_iterator = lo_results->get_iterator( ).

    WHILE lo_results_iterator->has_next( ) = abap_true.
      lo_result ?= lo_results_iterator->next( ).
      lv_result = lo_result->get( ).
      WRITE: / lv_result.
    ENDWHILE.

```
It's easy, isn't it?

### Debug

Use tcode `SRDEBUG` to activate remote debugging :wink: