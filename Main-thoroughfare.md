It starts at _int main(int argc, char* argv[])_, which is sadly divided by function with names like main_one, main_two all the way to main_seven.

What happens:
* init_console; initscrAlt; _gamelog; title_screen, creature_pool, locations_pool _ - are those singletons?
* Time initialistaion (mostly for log purposes)
* music_init, 
* set_title
* debug_init
* RNG_init
* console control obtained
* Kbd control obtained 
* load site map data
* Initialize sorting choices
* xml text loaded
* goverment initialized
* xml populated
* and at last we see a comment "main game loop"
* which resolves into function call
* title_screen::getInstance().mode_title(); 

As i can see, some major input and output manipulation already happens here, and there are several instances of outputing text: once in title\status part of the window, and errors