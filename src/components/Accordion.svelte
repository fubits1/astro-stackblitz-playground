<script>
  let items = [
    {
      id: 1,
      title: "What payment methods do you accept?",
      content: "We accept all major credit cards, PayPal, and bank transfers for annual subscriptions.",
      isOpen: false
    },
    {
      id: 2,
      title: "How do I cancel my subscription?",
      content: "You can cancel your subscription at any time from your account settings. Your access will continue until the end of your billing period.",
      isOpen: false
    },
    {
      id: 3,
      title: "Do you offer refunds?",
      content: "We offer a 30-day money-back guarantee for all new subscriptions. Contact our support team to process your refund.",
      isOpen: false
    },
    {
      id: 4,
      title: "Can I upgrade or downgrade my plan?",
      content: "Yes, you can change your plan at any time. Changes will be prorated and reflected in your next billing cycle.",
      isOpen: false
    },
    {
      id: 5,
      title: "Is there a free trial available?",
      content: "We offer a 14-day free trial for all new users. No credit card required to get started.",
      isOpen: false
    }
  ];

  function toggleItem(id) {

    items = items.map(item => ({
      ...item,
      isOpen: item.id === id ? !item.isOpen : false
    }));
  }
</script>

<div class="accordion">
  {#each items as item (item.id)}
    <div class="accordion-item" class:open={item.isOpen}>
      <button 
        class="accordion-trigger" 
        on:click={() => toggleItem(item.id)}
        aria-expanded={item.isOpen}
      >
        <span class="accordion-title">{item.title}</span>
        <span class="accordion-icon" class:rotated={item.isOpen}>
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
            <path d="M6 9L12 15L18 9" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </span>
      </button>
      <div class="accordion-content" class:expanded={item.isOpen}>
        <div class="accordion-body">
          <p>{item.content}</p>
        </div>
      </div>
    </div>
  {/each}
</div>

<style>
  .accordion {
    width: 100%;
    max-width: 700px;
    margin: 0 auto;
    font-family: 'Courier New', monospace;
  }

  .accordion-item {
    background: #ffffff;
    border: 4px solid #000000;
    margin-bottom: 8px;
    box-shadow: 8px 8px 0px #000000;
    transition: all 0.1s ease;
  }

  .accordion-item:hover {
    transform: translate(-2px, -2px);
    box-shadow: 10px 10px 0px #000000;
  }

  .accordion-item.open {
    background: #ffff00;
    border-color: #000000;
  }

  .accordion-trigger {
    width: 100%;
    padding: 20px 24px;
    background: none;
    border: none;
    text-align: left;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 18px;
    font-weight: 900;
    color: #000000;
    font-family: 'Courier New', monospace;
    text-transform: uppercase;
    letter-spacing: 1px;
    transition: none;
  }

  .accordion-trigger:hover {
    background: none;
  }

  .accordion-item.open .accordion-trigger {
    background: #ffff00;
  }

  .accordion-title {
    flex: 1;
    text-align: left;
  }

  .accordion-icon {
    color: #000000;
    transition: transform 0.2s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-left: 16px;
    font-weight: 900;
  }

  .accordion-icon.rotated {
    transform: rotate(180deg);
  }

  .accordion-content {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease;
    background: #ffff00;
  }

  .accordion-content.expanded {
    max-height: 300px;
  }

  .accordion-body {
    padding: 0 24px 24px 24px;
    border-top: 3px solid #000000;
  }

  .accordion-body p {
    margin: 16px 0 0 0;
    color: #000000;
    font-size: 16px;
    line-height: 1.5;
    font-family: 'Courier New', monospace;
    font-weight: 600;
  }

  .accordion-trigger:focus {
    outline: none;
  }

  .accordion-trigger:focus-visible {
    outline: 4px solid #ff0080;
    outline-offset: -4px;
  }

  /* Additional neobrutalism effects */
  .accordion-item:active {
    transform: translate(2px, 2px);
    box-shadow: 4px 4px 0px #000000;
  }
</style>