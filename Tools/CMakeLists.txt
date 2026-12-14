set(classes 
    Tool.cpp
    Tools.cpp
    MiniDump.cpp
    ExceptionBase.cpp 
)

set(headers 
    Tools.hpp
    Tool.hpp
    MiniDump.hpp
    ToolsExport.h
    ToolsException.hpp
    ExceptionBase.hpp
)
vcov_module_add_module(Tools CLASSES ${classes} HEADERS ${headers})
target_link_libraries(Tools PUBLIC Poco::Foundation)
vcov_module_add_testing()