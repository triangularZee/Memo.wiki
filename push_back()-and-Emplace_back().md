push_back() 과 emplace_Back

push_back()은 preprocess로 argument로 들어온 parameter를 object construct하고  push_back() 과정에서 object를 하나 contruct하여 전처리에서 constructed object를 복사한다.
push_back이 끝나면 함수 내부에서 생성한 object를 소멸해주고 그 이후 preprocess에서 생성한 object를 소멸시켜준다.

emplace_Back()은 forward parameter to a function-inner object. push_back에서 전처리에서 진행되었던 전처리과정 생략. 



So why didn't they implement the right version of emplace_back in MSVC? Actually, it bugged me too a while ago, so I asked the same question on the Visual C++ blog. Here is the answer from Stephan T Lavavej, the official maintainer of the Visual C++ standard library implementation at Microsoft.


Q: Are beta 2 emplace functions just some kind of placeholder right now?
A: As you may know, variadic templates aren't implemented in VC10. We simulate them with preprocessor machinery for things like make_shared<T>(), tuple, and the new things in <functional>. This preprocessor machinery is relatively difficult to use and maintain. Also, it significantly affects compilation speed, as we have to repeatedly include subheaders. Due to a combination of our time constraints and compilation speed concerns, we haven't simulated variadic templates in our emplace functions.
When variadic templates are implemented in the compiler, you can expect that we'll take advantage of them in the libraries, including in our emplace functions. We take conformance very seriously, but unfortunately, we can't do everything all at once.


아직 전처리기, 컴파일러 등에서의 variadic template 관련해 최적화 문제 해결이 안되었음. 