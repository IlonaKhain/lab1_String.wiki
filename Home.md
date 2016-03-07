Welcome to the lab1_String wiki!
  This project is one of the solutions of following task:

Write a program that reverses the words in given sentence.
Example: "C# is not C++, not PHP and not Delphi!" -->
"Delphi not and PHP, not C++ not is C#!".

  You can use this program as a part of of big project where you need to use reversing sentences. Projects like some game, where user input words and them are outputted in reverse order.

  We created the `class StringReverter `with method `public string RevertContent()`. This method contains from 2 parts: reversing words and saving given order of punctuation.

  Here are you can get acquainted with firs part
`string[] words = Content.Split(punctuationMarks, StringSplitOptions.RemoveEmptyEntries);
            Array.Reverse(words);`

Good luck!