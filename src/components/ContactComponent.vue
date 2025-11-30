<template>
  <div
    class="text-center text-[#0c4a2b] text-2xl p-4 xl:text-4xl lg:text-3xl md:text-2xl sm:text-xl"
  >
    <span class="font-[headline]">L</span>
    EAVE YOUR CONTACTS AND WE WILL CONTACT YOU
  </div>
  <div
    class="bg-[url('../assets/images/form.png')] bg-no-repeat h-[400px] relative bg-contain bg-top"
  >
    <form
      class="absolute inset-0 z-10 flex flex-col justify-center items-center gap-4"
    >
      <input
        type="text"
        placeholder="Name"
        class="block focus:outline-green-200 bg-white/60 rounded-md p-1.5 focus:bg-white/90"
      />
      <input
        type="text"
        key=""
        placeholder="Phone number"
        class="block focus:outline-green-200 bg-white/60 rounded-md p-1.5 focus:bg-white/90"
      />
      <input
        type="text"
        placeholder="comment"
        class="block focus:outline-green-200 bg-white/60 rounded-md p-1.5 focus:bg-white/90"
      />
      <label class="flex items-center gap-2 text-white">
        <input
          type="checkbox"
          class="focus:outline-green-200 bg-white/60 rounded-md p-1.5"
        />
        i agree to the terms
      </label>
      <button
        type="submit"
        class="bg-[#0c4a2b] shadow-2xl shadow-black
         hover:shadow-none hover:bg-[#054022] text-white focus:outline-green-200  rounded-full py-1.5 px-16 "
      >
        SUBMIT
      </button>
    </form>
  </div>
  <div class="h-96"></div>
</template>

<script setup></script>
