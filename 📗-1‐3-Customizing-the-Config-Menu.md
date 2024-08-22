# Before You Begin / Intro to Sass

**Sass is a style programming language used by FrayTools plugins to quickly apply designs to rendered components.** <br/>
It is similar to CSS, but provides a much easier syntax as well as a lot more features.

I won't be covering Sass in this tutorial, but it is recommended to know how it works for future use. <br/>
You can learn more about Sass [here.](https://sass-lang.com/)

# Customizing Config Menu

## Background 
First thing to tackle: Masking this black background.

![image](https://github.com/user-attachments/assets/9048c5ef-19c0-46a1-b4d1-235057ca7e4e)

### Open MyExample____Plugin.tsx, and scroll down to `render()`.

**On the example metadata plugin, it should be on line 124.**

![image](https://github.com/user-attachments/assets/a8354d5f-e1a4-4351-8e2f-52ed7248b716)

### Change the `background` from #000000 to #111111.

Only change the first div, not the one called My____AssetComponent. <br/>

![image](https://github.com/user-attachments/assets/62bfd8df-5973-4507-83ce-276a2a8e092c)

Save it when complete. Make sure that you've run `npm run dev`.


_**It's as simple as that!**_

![image](https://github.com/user-attachments/assets/809c61be-752f-42ec-86ed-7555142e4d7a)

## Text

You can format your text however you want, but I'll be showing you my preferred way of setting it up.

### Add `textAlign: 'center'` to your list of styles.

![image](https://github.com/user-attachments/assets/14df18f8-4ff9-491a-8686-1480520afb9b)


### Add a header to your menu.

![image](https://github.com/user-attachments/assets/80703e39-c7da-4081-a766-f4bb765e2bc4)

Save once you're done.

_**See how easy it is?**_

![image](https://github.com/user-attachments/assets/871dc5f6-6d83-404d-a07a-a7b8309b12c0)

In the next tutorial, you will learn about the four core plugin types as well as their unique qualities.

### Next: The Four Plugin Types