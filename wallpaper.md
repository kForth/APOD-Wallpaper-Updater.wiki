Module apod_wallpaper_updater.wallpaper
=======================================
Cross-platform module for setting the desktop wallpaper.

Functions
---------

    
`get_config_dir(app_name: str) ‑> str`
:   Returns the configuration directory for the given application name.

    
`get_desktop_environment() ‑> str`
:   Returns the name of the current desktop environment.

    
`get_home_dir() ‑> str`
:   Returns the home directory of the current user.

    
`is_running(process: str) ‑> bool`
:   Returns whether a process with the given name is (likely) currently running.
    
    Uses a basic text search, and so may have false positives.

    
`set_wallpaper(file_loc: str, first_run: bool = True)`
:   Sets the wallpaper to the given file location.