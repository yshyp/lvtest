<template>
  <div id="app" class="container mt-5">
    <div class="row">
      <div class="col-12">
        <h1 class="mb-4">Task Management</h1>
        
        <!-- Task Form -->
        <div class="card mb-4">
          <div class="card-header">
            <h3>{{ editingTask ? 'Edit Task' : 'Create New Task' }}</h3>
          </div>
          <div class="card-body">
            <form @submit.prevent="saveTask">
              <div class="mb-3">
                <label for="title" class="form-label">Title</label>
                <input
                  type="text"
                  class="form-control"
                  id="title"
                  v-model="taskForm.title"
                  required
                />
              </div>
              <div class="mb-3">
                <label for="description" class="form-label">Description</label>
                <textarea
                  class="form-control"
                  id="description"
                  v-model="taskForm.description"
                  rows="3"
                ></textarea>
              </div>
              <div class="mb-3">
                <label for="status" class="form-label">Status</label>
                <select
                  class="form-select"
                  id="status"
                  v-model="taskForm.status"
                  required
                >
                  <option value="pending">Pending</option>
                  <option value="in_progress">In Progress</option>
                  <option value="completed">Completed</option>
                </select>
              </div>
              <button type="submit" class="btn btn-primary">
                {{ editingTask ? 'Update Task' : 'Create Task' }}
              </button>
              <button
                v-if="editingTask"
                type="button"
                class="btn btn-secondary ms-2"
                @click="cancelEdit"
              >
                Cancel
              </button>
            </form>
          </div>
        </div>

        <!-- Tasks List -->
        <div class="card">
          <div class="card-header">
            <h3>Tasks List</h3>
          </div>
          <div class="card-body">
            <div v-if="loading" class="text-center">
              <div class="spinner-border" role="status">
                <span class="visually-hidden">Loading...</span>
              </div>
            </div>
            <div v-else-if="tasks.length === 0" class="text-center text-muted">
              <p>No tasks found. Create your first task!</p>
            </div>
            <div v-else class="table-responsive">
              <table class="table table-hover">
                <thead>
                  <tr>
                    <th>Title</th>
                    <th>Description</th>
                    <th>Status</th>
                    <th>Created At</th>
                    <th>Actions</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="task in tasks" :key="task.id">
                    <td>{{ task.title }}</td>
                    <td>{{ task.description || '-' }}</td>
                    <td>
                      <span
                        class="badge"
                        :class="{
                          'bg-warning': task.status === 'pending',
                          'bg-info': task.status === 'in_progress',
                          'bg-success': task.status === 'completed',
                        }"
                      >
                        {{ formatStatus(task.status) }}
                      </span>
                    </td>
                    <td>{{ formatDate(task.created_at) }}</td>
                    <td>
                      <button
                        class="btn btn-sm btn-primary me-1"
                        @click="editTask(task)"
                      >
                        Edit
                      </button>
                      <button
                        class="btn btn-sm btn-danger"
                        @click="deleteTask(task.id)"
                      >
                        Delete
                      </button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'App',
  data() {
    return {
      tasks: [],
      loading: false,
      editingTask: null,
      taskForm: {
        title: '',
        description: '',
        status: 'pending',
      },
    };
  },
  mounted() {
    this.fetchTasks();
  },
  methods: {
    async fetchTasks() {
      this.loading = true;
      try {
        const response = await axios.get('/tasks');
        this.tasks = response.data;
      } catch (error) {
        console.error('Error fetching tasks:', error);
        alert('Failed to fetch tasks. Please try again.');
      } finally {
        this.loading = false;
      }
    },
    async saveTask() {
      try {
        if (this.editingTask) {
          // Update existing task
          await axios.put(`/tasks/${this.editingTask.id}`, this.taskForm);
        } else {
          // Create new task
          await axios.post('/tasks', this.taskForm);
        }
        this.resetForm();
        this.fetchTasks();
      } catch (error) {
        console.error('Error saving task:', error);
        const message = error.response?.data?.message || 'Failed to save task. Please try again.';
        alert(message);
      }
    },
    editTask(task) {
      this.editingTask = task;
      this.taskForm = {
        title: task.title,
        description: task.description || '',
        status: task.status,
      };
      // Scroll to form
      window.scrollTo({ top: 0, behavior: 'smooth' });
    },
    cancelEdit() {
      this.resetForm();
    },
    async deleteTask(taskId) {
      if (!confirm('Are you sure you want to delete this task?')) {
        return;
      }
      try {
        await axios.delete(`/tasks/${taskId}`);
        this.fetchTasks();
      } catch (error) {
        console.error('Error deleting task:', error);
        alert('Failed to delete task. Please try again.');
      }
    },
    resetForm() {
      this.editingTask = null;
      this.taskForm = {
        title: '',
        description: '',
        status: 'pending',
      };
    },
    formatStatus(status) {
      return status.replace('_', ' ').replace(/\b\w/g, (l) => l.toUpperCase());
    },
    formatDate(dateString) {
      const date = new Date(dateString);
      return date.toLocaleDateString() + ' ' + date.toLocaleTimeString();
    },
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}

.container {
  max-width: 1200px;
}

.card {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  border: none;
  border-radius: 8px;
}

.card-header {
  background-color: #f8f9fa;
  border-bottom: 1px solid #dee2e6;
  padding: 1rem 1.5rem;
}

.card-header h3 {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
}

.btn {
  border-radius: 4px;
  padding: 0.5rem 1rem;
  font-weight: 500;
  transition: all 0.2s;
}

.btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.table {
  margin-bottom: 0;
}

.table th {
  font-weight: 600;
  border-top: none;
}

.badge {
  padding: 0.35em 0.65em;
  font-weight: 500;
}
</style>

