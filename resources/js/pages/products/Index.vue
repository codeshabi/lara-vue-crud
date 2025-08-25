<script lang="ts" setup>
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import Button from '@/components/ui/button/Button.vue';
import { Head , Link  , router } from '@inertiajs/vue3';
import PlaceholderPattern from '../components/PlaceholderPattern.vue';
import { usePage } from '@inertiajs/vue3';
import Alert from '@/components/ui/alert/Alert.vue';
import AlertTitle from '@/components/ui/alert/AlertTitle.vue';
import AlertDescription from '@/components/ui/alert/AlertDescription.vue';
import { Rocket } from 'lucide-vue-next';
import {
  Table,
  TableBody,
  TableCaption,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'

interface Product {
    id: number;
    name: string;
    price: number;
    description: string;
} 

interface Props {
    products: Product[];
}
const props = defineProps<Props>();

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Products',
        href: '/products',
    },

];

const handleDelete = (id: number) => {
    if (confirm('Are you sure you want to delete this product?')) {
        router.delete(route('products.destroy', { id }));
        console.log(`Product with ID ${id} deleted.`);
    }
};

const page = usePage();
</script>

<template>
  <Head title="Dashboard" />
  <AppLayout :breadcrumbs="breadcrumbs">
    <div class="p-4">
      <div v-if="page.props.flash.success" class="mb-4">
        <Alert class="bg-blue-200">
          <Rocket class="h-4 w-4" />
          <AlertTitle>Notification!</AlertTitle>
          <AlertDescription>
            {{ page.props.flash.success }}
          </AlertDescription>
        </Alert>
      </div>
      <Link :href="route('products.create')"><Button>Create a product</Button> </Link>
    </div>
    <div>
      <Table>
        <TableCaption>A list of your recent Products.</TableCaption>
        <TableHeader>
          <TableRow>
            <TableHead class="w-[100px]"> 
              ID
             </TableHead>
            <TableHead>Name</TableHead>
            <TableHead>Price</TableHead>
            <TableHead>Description</TableHead>
            <TableHead class="text-center">
              Action 
             </TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-for="product in props.products" :key="product.id">
            <TableCell>{{ product.id }}</TableCell>
            <TableCell>{{ product.name }}</TableCell>
            <TableCell>{{ product.price }}</TableCell>
            <TableCell>{{ product.description }}</TableCell>
            <TableCell class="text-center">
               <Link :href="route('products.edit', {id: product.id})"> <Button> Edit </Button> </Link>
               <Button @click="handleDelete(product.id)" variant="destructive" class="ml-2">Delete</Button>
             </TableCell>
          </TableRow>
        </TableBody>
      </Table>
    </div>
  </AppLayout>
</template>
