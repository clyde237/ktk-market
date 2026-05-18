<script>
  import '../app.css';
  import Header from '$components/Header.svelte';
  import Footer from '$components/Footer.svelte';
  import ShoppingCart from '$components/ShoppingCart.svelte';
  import { getCartItems } from '../store';
  import { createCart } from '$utils/shopify';
  /** @type {{children?: import('svelte').Snippet}} */
  let { children } = $props();

  let cartId;
  let checkoutUrl;
  let cartCreatedAt;
  let cartItems = $state([]);
  let showCart = $state(false);
  let loading = $state(false);

  $effect(() => {
    if (typeof window === 'undefined') return;

    void (async () => {
      cartId = JSON.parse(localStorage.getItem('cartId'));
      cartCreatedAt = JSON.parse(localStorage.getItem('cartCreatedAt'));
      checkoutUrl = JSON.parse(localStorage.getItem('cartUrl'));

      const currentDate = Date.now();
      const difference = currentDate - cartCreatedAt;
      const totalDays = Math.ceil(difference / (1000 * 3600 * 24));
      const cartIdExpired = totalDays > 6;

      if (cartId === 'undefined' || cartId === 'null' || cartIdExpired) {
        await callCreateCart();
      }
      await loadCart();
    })();

    const onKeyDown = (event) => {
      if (event.key === 'Escape') showCart = false;
    };
    document.addEventListener('keydown', onKeyDown);

    return () => {
      document.removeEventListener('keydown', onKeyDown);
    };
  });

  async function callCreateCart() {
    const cartRes = await createCart();

    if (typeof window !== 'undefined') {
      localStorage.setItem('cartCreatedAt', Date.now());
      localStorage.setItem('cartId', JSON.stringify(cartRes.body?.data?.cartCreate?.cart?.id));
      localStorage.setItem(
        'cartUrl',
        JSON.stringify(cartRes.body?.data?.cartCreate?.cart?.checkoutUrl)
      );
    }
  }

  async function loadCart() {
    const res = await getCartItems();
    cartItems = res?.body?.data?.cart?.lines?.edges;
  }

  async function openCart() {
    await loadCart();
    showCart = true;
  }
  function hideCart() {
    showCart = false;
  }

  function getCheckoutUrl() {
    window.open(checkoutUrl, '_blank');
    loading = false;
  }

  async function addToCart(variantId) {
  await fetch('/cart.json', {
    method: 'PATCH',
    body: JSON.stringify({ cartId, variantId })
  });
  await loadCart();
  loading = false;
}

  async function removeProduct(variantId, quantity, lineId) {
  if (typeof window !== 'undefined') {
    cartId = JSON.parse(localStorage.getItem('cartId'));
  }
  await fetch('/cart.json', {
    method: 'PUT',
    body: JSON.stringify({ cartId, lineId, quantity, variantId })
  });
  await loadCart();
  loading = false;
}
</script>

<main class={`${showCart ? 'h-screen' : 'min-h-screen'} text-white overflow-hidden`}>
  {#if showCart}
    <ShoppingCart
      items={cartItems}
      onClose={hideCart}
      onRemoveProduct={removeProduct}
      onAddProduct={addToCart}
      onCheckout={getCheckoutUrl}
      bind:loading
    />
  {/if}
  <Header {openCart} />
  <div class="min-h-screen overflow-scroll">
    {@render children?.()}
    <Footer />
  </div>
</main>
