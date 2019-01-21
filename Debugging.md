loggers:
    cpkernel.io:
        level: ERROR
        handlers: [error_file_handler]
        propagate: no
    cpkernel.cosipy_core:
        level: ERROR 
        handlers: [error_file_handler]
        propagate: no
    cpkernel.grid:
        level: ERROR 
        handlers: [debug_file_handler]
