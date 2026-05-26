<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen && backlogItem" class="modal-overlay" @click="close">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">{{ mode === 'create' ? 'Create Purchase Order' : 'Purchase Order' }}</h3>
            <button class="close-button" @click="close">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M15 5L5 15M5 5L15 15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>

          <div class="modal-body">
            <div class="item-summary">
              <div class="item-info">
                <div class="item-name">{{ backlogItem.item_name }}</div>
                <div class="item-meta">{{ backlogItem.item_sku }} &middot; Order {{ backlogItem.order_id }}</div>
              </div>
              <span class="priority-badge" :class="backlogItem.priority">{{ backlogItem.priority }} Priority</span>
            </div>

            <div class="shortage-row">
              <div class="shortage-stat">
                <div class="stat-label">Needed</div>
                <div class="stat-value">{{ backlogItem.quantity_needed }}</div>
              </div>
              <div class="shortage-stat">
                <div class="stat-label">Available</div>
                <div class="stat-value">{{ backlogItem.quantity_available }}</div>
              </div>
              <div class="shortage-stat danger">
                <div class="stat-label">Shortage</div>
                <div class="stat-value">{{ shortage }}</div>
              </div>
            </div>

            <!-- Create mode: form -->
            <form v-if="mode === 'create'" @submit.prevent="submit" class="po-form">
              <div v-if="submitError" class="form-error">{{ submitError }}</div>

              <div class="form-group">
                <label>Supplier Name</label>
                <input v-model="form.supplier_name" type="text" required placeholder="Enter supplier name" />
              </div>

              <div class="form-row">
                <div class="form-group">
                  <label>Quantity</label>
                  <input v-model.number="form.quantity" type="number" required min="1" />
                </div>
                <div class="form-group">
                  <label>Unit Cost ($)</label>
                  <input v-model.number="form.unit_cost" type="number" required min="0" step="0.01" placeholder="0.00" />
                </div>
              </div>

              <div class="form-group">
                <label>Expected Delivery Date</label>
                <input v-model="form.expected_delivery_date" type="date" required />
              </div>

              <div class="form-group">
                <label>Notes <span class="optional">(optional)</span></label>
                <textarea v-model="form.notes" rows="3" placeholder="Add any notes..."></textarea>
              </div>

              <div class="form-actions">
                <button type="button" class="btn-secondary" @click="close">Cancel</button>
                <button type="submit" class="btn-primary" :disabled="submitting">
                  {{ submitting ? 'Creating...' : 'Create Purchase Order' }}
                </button>
              </div>
            </form>

            <!-- View mode -->
            <div v-else class="view-mode">
              <div class="view-message">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="10" stroke="#059669" stroke-width="2"/>
                  <path d="M7 12l3 3 7-7" stroke="#059669" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                <span>A purchase order has been created for this item.</span>
              </div>
              <div class="form-actions">
                <button type="button" class="btn-secondary" @click="close">Close</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script>
import { ref, computed, watch } from 'vue'
import { api } from '../api'

export default {
  name: 'PurchaseOrderModal',
  props: {
    isOpen: { type: Boolean, default: false },
    backlogItem: { type: Object, default: null },
    mode: { type: String, default: 'create' }
  },
  emits: ['close', 'po-created'],
  setup(props, { emit }) {
    const submitting = ref(false)
    const submitError = ref(null)
    const form = ref({ supplier_name: '', quantity: 0, unit_cost: '', expected_delivery_date: '', notes: '' })

    const shortage = computed(() => {
      if (!props.backlogItem) return 0
      return props.backlogItem.quantity_needed - props.backlogItem.quantity_available
    })

    watch(() => [props.isOpen, props.backlogItem], ([open]) => {
      if (open && props.backlogItem) {
        form.value = {
          supplier_name: '',
          quantity: shortage.value,
          unit_cost: '',
          expected_delivery_date: '',
          notes: ''
        }
        submitError.value = null
      }
    })

    const close = () => emit('close')

    const submit = async () => {
      submitting.value = true
      submitError.value = null
      try {
        const result = await api.createPurchaseOrder({
          backlog_item_id: props.backlogItem.id,
          supplier_name: form.value.supplier_name,
          quantity: form.value.quantity,
          unit_cost: form.value.unit_cost,
          expected_delivery_date: form.value.expected_delivery_date,
          notes: form.value.notes || undefined
        })
        emit('po-created', result)
      } catch (err) {
        submitError.value = 'Failed to create purchase order. Please try again.'
      } finally {
        submitting.value = false
      }
    }

    return { form, submitting, submitError, shortage, close, submit }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 1rem;
}

.modal-container {
  background: white;
  border-radius: 12px;
  width: 100%;
  max-width: 520px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.modal-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}

.close-button {
  background: none;
  border: none;
  color: #64748b;
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 4px;
  display: flex;
}

.close-button:hover { color: #0f172a; background: #f1f5f9; }

.modal-body { padding: 1.5rem; }

.item-summary {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1.25rem;
}

.item-name {
  font-size: 1rem;
  font-weight: 600;
  color: #0f172a;
}

.item-meta {
  font-size: 0.813rem;
  color: #64748b;
  margin-top: 0.25rem;
}

.priority-badge {
  display: inline-block;
  padding: 0.25rem 0.625rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: capitalize;
}

.priority-badge.high { background: #fecaca; color: #991b1b; }
.priority-badge.medium { background: #fed7aa; color: #92400e; }
.priority-badge.low { background: #dbeafe; color: #1e40af; }

.shortage-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.75rem;
  margin-bottom: 1.5rem;
  padding: 1rem;
  background: #f8fafc;
  border-radius: 8px;
}

.shortage-stat { text-align: center; }
.shortage-stat .stat-label { font-size: 0.75rem; color: #64748b; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; }
.shortage-stat .stat-value { font-size: 1.25rem; font-weight: 700; color: #0f172a; margin-top: 0.25rem; }
.shortage-stat.danger .stat-value { color: #dc2626; }

.po-form { display: flex; flex-direction: column; gap: 1rem; }

.form-error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 0.75rem;
  border-radius: 6px;
  font-size: 0.875rem;
}

.form-group { display: flex; flex-direction: column; gap: 0.375rem; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 0.75rem; }

.form-group label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #374151;
}

.optional { font-weight: 400; color: #9ca3af; }

.form-group input,
.form-group textarea {
  padding: 0.5rem 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 0.875rem;
  color: #0f172a;
  outline: none;
  transition: border-color 0.15s;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus { border-color: #2563eb; box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1); }

.form-group textarea { resize: vertical; }

.form-actions { display: flex; justify-content: flex-end; gap: 0.75rem; margin-top: 0.5rem; }

.btn-secondary {
  padding: 0.5rem 1rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  background: white;
  color: #374151;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
}

.btn-secondary:hover { background: #f8fafc; }

.btn-primary {
  padding: 0.5rem 1.25rem;
  border: none;
  border-radius: 6px;
  background: #2563eb;
  color: white;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
}

.btn-primary:hover:not(:disabled) { background: #1d4ed8; }
.btn-primary:disabled { opacity: 0.6; cursor: not-allowed; }

.view-mode {}

.view-message {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-radius: 8px;
  color: #065f46;
  font-size: 0.875rem;
  font-weight: 500;
  margin-bottom: 1.5rem;
}

.modal-enter-active, .modal-leave-active { transition: all 0.2s ease; }
.modal-enter-from, .modal-leave-to { opacity: 0; }
.modal-enter-from .modal-container, .modal-leave-to .modal-container { transform: scale(0.95); }
</style>
