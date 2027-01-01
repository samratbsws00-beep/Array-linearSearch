# Array-linearSearch
public class java{
    public static void linearSearch(int arr[], int key){
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == key) {
                System.out.println("Element found at index: " + i);
                return;
            }
        }
        System.out.println("Element not found");
    }
    public static void main (String[]args){
        int []arr = {2,3,4,5,6,9,8,4};
        int key = 6;
        linearSearch(arr, key);
    }
}
