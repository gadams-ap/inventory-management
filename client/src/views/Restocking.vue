<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Recommendations</h2>
      <p>Cross-reference demand forecasts with inventory to plan restocking within budget.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Section -->
      <div class="card budget-card">
        <div class="budget-header">
          <div class="budget-label">Available Budget</div>
          <div class="budget-amount">{{ formatCurrency(budget) }}</div>
        </div>
        <input
          type="range"
          class="budget-slider"
          min="1000"
          max="500000"
          step="1000"
          v-model.number="budget"
        />
        <div class="budget-remaining">
          Remaining after selections:
          <strong>{{ formatCurrency(budget - recommendationsTotal) }}</strong>
        </div>
      </div>

      <!-- Success Banner -->
      <div v-if="submittedOrder" class="success-banner">
        <div class="success-content">
          <div class="success-title">
            Order <strong>{{ submittedOrder.order_number }}</strong> submitted successfully
          </div>
          <div class="success-meta">
            Estimated delivery: {{ formatDate(submittedOrder.estimated_delivery) }}
          </div>
        </div>
        <button class="btn btn-primary" @click="resetOrder">Place Another Order</button>
      </div>

      <!-- Recommendations Table -->
      <div v-if="!submittedOrder" class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <span class="item-count">{{ recommendations.length }} item{{ recommendations.length !== 1 ? 's' : '' }}</span>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No items fit within the current budget. Try increasing your budget.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Qty to Restock</th>
                <th>Unit Cost</th>
                <th>Line Total</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku">
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>
                  <span :class="['badge', trendBadgeClass(item.trend)]">{{ item.trend }}</span>
                </td>
                <td>{{ item.quantity.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td><strong>{{ formatCurrency(item.line_total) }}</strong></td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="summary-row">
                <td colspan="5"><strong>Total</strong></td>
                <td><strong>{{ formatCurrency(recommendationsTotal) }}</strong></td>
              </tr>
            </tfoot>
          </table>
        </div>

        <div class="order-actions">
          <button
            class="btn btn-primary"
            :disabled="recommendations.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Submitting...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(50000)
    const demandForecasts = ref([])
    const inventoryItems = ref([])
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const submittedOrder = ref(null)

    const trendPriority = { increasing: 0, stable: 1, decreasing: 2 }

    const recommendations = computed(() => {
      const candidates = []

      for (const forecast of demandForecasts.value) {
        if (forecast.forecasted_demand <= forecast.current_demand) continue

        const inv = inventoryItems.value.find(item => item.sku === forecast.item_sku)
        if (!inv) continue

        const gap = forecast.forecasted_demand - forecast.current_demand
        const line_total = gap * inv.unit_cost

        candidates.push({
          sku: forecast.item_sku,
          name: forecast.item_name,
          trend: forecast.trend,
          quantity: gap,
          unit_cost: inv.unit_cost,
          line_total
        })
      }

      // Sort: trend priority first, then line_total ascending within same trend
      // Ascending order ensures adding budget monotonically adds more items
      candidates.sort((a, b) => {
        const trendDiff = (trendPriority[a.trend] ?? 99) - (trendPriority[b.trend] ?? 99)
        if (trendDiff !== 0) return trendDiff
        return a.line_total - b.line_total
      })

      // Greedy selection within budget
      const selected = []
      let remaining = budget.value

      for (const item of candidates) {
        if (item.line_total <= remaining) {
          selected.push(item)
          remaining -= item.line_total
        }
      }

      return selected
    })

    const recommendationsTotal = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.line_total, 0)
    })

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        demandForecasts.value = forecasts
        inventoryItems.value = inventory
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      try {
        const result = await api.submitRestockingOrder(recommendations.value)
        submittedOrder.value = result
      } catch (err) {
        error.value = 'Failed to submit order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    const resetOrder = () => {
      submittedOrder.value = null
    }

    const formatCurrency = (value) => {
      return value.toLocaleString('en-US', { style: 'currency', currency: 'USD' })
    }

    const formatDate = (dateStr) => {
      const d = new Date(dateStr)
      if (isNaN(d.getTime())) return dateStr
      return d.toLocaleDateString()
    }

    const trendBadgeClass = (trend) => {
      const map = { increasing: 'increasing', stable: 'stable', decreasing: 'decreasing' }
      return map[trend] || 'stable'
    }

    onMounted(loadData)

    return {
      budget,
      demandForecasts,
      inventoryItems,
      loading,
      error,
      submitting,
      submittedOrder,
      recommendations,
      recommendationsTotal,
      placeOrder,
      resetOrder,
      formatCurrency,
      formatDate,
      trendBadgeClass
    }
  }
}
</script>

<style scoped>
.budget-card {
  margin-bottom: 1.25rem;
}

.budget-header {
  display: flex;
  align-items: baseline;
  gap: 1.5rem;
  margin-bottom: 1rem;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-amount {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  margin-bottom: 0.75rem;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-remaining {
  font-size: 0.875rem;
  color: #64748b;
}

.budget-remaining strong {
  color: #0f172a;
}

.success-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 10px;
  padding: 1.25rem 1.5rem;
  margin-bottom: 1.25rem;
  gap: 1rem;
}

.success-title {
  font-size: 1rem;
  color: #065f46;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.success-meta {
  font-size: 0.875rem;
  color: #047857;
}

.item-count {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.empty-state {
  text-align: center;
  padding: 3rem 1.5rem;
  color: #64748b;
  font-size: 0.938rem;
}

tfoot .summary-row td {
  border-top: 2px solid #e2e8f0;
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
  background: #f8fafc;
  font-size: 0.875rem;
  color: #0f172a;
}

.order-actions {
  display: flex;
  justify-content: flex-end;
  padding: 1rem 0.75rem 0.25rem;
  border-top: 1px solid #f1f5f9;
  margin-top: 0.5rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  border: none;
  transition: all 0.2s ease;
  text-decoration: none;
}

.btn-primary {
  background: #2563eb;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
